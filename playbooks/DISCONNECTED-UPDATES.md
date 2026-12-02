# Disconnected Day 2 Update Process

This document describes the roles and playbook used to update an already-deployed
disconnected Hub+Spoke environment (`hub-spoke-disconnected-setup.yaml`): OpenShift
minor/patch version updates, and operator/catalog Day 2 updates. It only applies
after `migrate_mirror` has run — i.e. Quay on the hub is the live mirror registry
and the jumphost mirror has (or could be) decommissioned.

It does **not** apply to the connected (`hub-spoke-setup.yaml` / `hub-spoke-ipi-setup*.yaml`)
or Nutanix playbooks — those clusters update via the normal OperatorHub/Cincinnati
graph and are out of scope here.

## Design goals

- **One inventory, one mechanism.** No new per-version variables. A version bump is
  just editing the same `openshift_version` / `ocp_patch_version` / `disconnected.operators[].channels`
  values already used for initial install, in the same inventory file, then
  re-running a playbook. Nothing in the roles hardcodes a version.
- **Mirror → Catalog → Operators → Platform**, in that order, matching the order
  components actually depend on each other. Each phase is its own tag, re-runnable
  independently, mirroring the existing `jumphost` / `hub` / `spokes` / `migrate_mirror`
  / `verify` tag structure in `hub-spoke-disconnected-setup.yaml`.
- **Hub and spokes both upgrade via a direct `oc adm upgrade --to-image=<digest>`**
  against each cluster's own kubeconfig. Spokes initially also used ACM's
  documented `ClusterCurator` (`desiredCuration: upgrade`) mechanism, but that
  was found live to be fundamentally broken for a disconnected cluster:
  curator validates `desiredUpdate` against the spoke's `availableUpdates`/
  `conditionalUpdates`, both empty with no reachable Cincinnati graph, so the
  curator job fails in seconds ("Provided version is not valid") while still
  reporting `status: "True"` on its own `clustercurator-job` condition (only
  `.reason` distinguishes success from `Job_failed`) — the real failure only
  surfaced after a 2-hour poll timeout. `ClusterImageSet` is still created for
  visibility/consistency with initial provisioning but is no longer
  load-bearing for the upgrade itself.
- **Reuse proven, bug-fixed logic** rather than re-implementing it: the new mirror
  role shares the `ImageSetConfiguration` template with `mirror_ocp_content` and
  the Quay repo-creation race workaround (`remirror_to_quay/tasks/converge_unauthorized.yml`,
  a concurrent first-push token race in Quay's auth path — see commit `df58ea1`)
  rather than duplicating it.
- **MCO-safe waits everywhere.** Every MachineConfigPool wait uses the two-step
  "wait for Updating=True, then wait for Updated=True" pattern. A bare
  `Updated=True` wait can pass against a stale condition left over from a prior
  roll (see commit `eb0f9f0`) — this bit the initial-install
  playbook once already and the update playbook performs the same class of
  MachineConfig-triggering operations (new IDMS, new CatalogSource digest).

## New roles

| Role | Target | Purpose |
|---|---|---|
| `ocp/mirror_update_content` | hub (jumphost/local) | Re-mirrors the OCP release + operator catalogs described by the *current* inventory (`openshift_version`, `ocp_patch_version`, `disconnected.operators`) directly into the existing Quay instance on the hub. Shares `mirror_ocp_content`'s `ImageSetConfiguration` template and `remirror_to_quay`'s Quay race-convergence logic. |
| `ocp/update_catalog_source` | hub + spokes | Applies the new IDMS and patches the `redhat-operators` CatalogSource (hub directly, spokes via `ManifestWork`) to the freshly mirrored catalog digest. Reuses the same `ManifestWork` object names `patch_cluster_idms` created, so there is always exactly one steady-state object per cluster, not one per update. |
| `ocp/approve_install_plans` | hub + spokes | Generic: finds OLM `Subscription`s in `UpgradePending` and approves their `InstallPlan` if `installPlanApproval: Manual`, then waits for the corresponding CSV to reach `Succeeded`. Not tied to any specific operator or version. |
| `ocp/verify_cluster_update` | hub + spokes | Pre-flight (no ClusterOperator degraded, MCPs settled) and post-flight (ClusterVersion at target, ClusterOperators healthy, MCPs `Updated`) health gate. Mode selected by `verify_cluster_update_mode: preflight|postflight`. |
| `ocp/update_ocp_hub` | hub only | Self-managed upgrade: resolves the mirrored release's digest, `oc adm upgrade --to-image=<digest> --allow-explicit-upgrade`, then the MCO-safe wait pattern until `ClusterVersion` reports the target version and is no longer `Progressing`. |
| `acm/update_ocp_spoke` | spokes (own kubeconfig) | Same direct `oc adm upgrade --to-image=<digest>` approach as the hub, run against the spoke's own kubeconfig (not ACM's `ClusterCurator`, which doesn't work in a disconnected environment — see above). Also still creates/reuses a `ClusterImageSet` for visibility/consistency with initial provisioning. |
| `ocp/update_manual_cloud_credentials` | hub + spokes | Day 2 counterpart to `ocp/create_manual_cloud_credentials`. Minor bumps on a `credentialsMode: Manual` cluster are blocked by `MissingUpgradeableAnnotation` on the CVO `Upgradeable` condition until `cloudcredential.operator.openshift.io/cluster` is annotated `cloudcredential.openshift.io/upgradeable-to: "<target>"`. Re-extracts `CredentialsRequest`s from the target release image, creates a Secret for any that are new (this repo reuses the same long-lived AWS admin credentials for every `CredentialsRequest`, so there's no IAM policy to diff — just new namespaces/Secrets), prints what's new, then sets the annotation. No-op on non-Manual clusters. Called from `update_ocp_hub`/`update_ocp_spoke` only on a minor bump; `ocp/verify_cluster_update`'s preflight assertion excludes `MissingUpgradeableAnnotation` accordingly (same treatment as `ClusterVersionOverridesSet`). |

## Standalone: `check-operator-channels.yaml`

Before bumping `openshift_version` for a minor update, it's useful to know
which of the currently-configured `disconnected.operators[].channels` /
`disconnected.community_operators[].channels` entries are still valid for the
OCP minor you're moving to — channel names get renamed/retired across minors.
This playbook answers that without touching any cluster or mirroring
anything:

```bash
cd playbooks
ansible-playbook check-operator-channels.yaml -i inventory-disconnected.yaml \
  -e target_ocp_version=4.22
```

It renders (`opm render`) the `redhat-operator-index`/`community-operator-index`
catalog for the *target* minor and reports, per operator, whether the
currently-configured channel name still exists in that catalog, listing the
available alternatives if not. This is advisory, not authoritative: "channel
still present" is the one compatibility signal reliably available for every
operator — OLM catalogs don't consistently expose a machine-readable "supports
OCP X.Y" property, so always cross-check the operator's own release notes
before committing to a channel bump. Uses `opm`, downloaded on demand from the
same `mirror.openshift.com` client-tools layout `oc`/`oc-mirror` already come
from (not one of the usual `install_disconnected_prerequisites` binaries,
since it's only needed for this check).

## New playbook: `disconnected-update.yaml`

```bash
cd playbooks
ansible-playbook disconnected-update.yaml -i inventory-disconnected.yaml
```

Phases (tags), run in order by default:

| Tag | Hosts | What it does |
|---|---|---|
| `preflight` | hub, spokes | Health gate — refuses to proceed if any ClusterOperator is degraded or an MCP is mid-roll. |
| `mirror` | hub | `configure_quay_mirror` (re-derive live Quay route + robot credentials — these are not persisted facts) then `mirror_update_content`. |
| `catalog` | hub, spokes | `update_catalog_source`, then wait for CatalogSources `READY` (reuses `verify_mirror_health`). |
| `gitops` | hub | Re-clones each `gitops-install-*` repo at its inventory `*_git_repo_revision`, re-pushes to the hub's internal Gitea, re-applies `argo/apps_install_{acm,odf,mco,quay}` (patches each ArgoCD Application's `targetRevision` in place), then waits for Argo apps to settle. Required for any ArgoCD-managed operator's Subscription channel to actually move — see Notes below. |
| `operators` | hub, spokes | `approve_install_plans`. |
| `ocp_hub` | hub | `update_ocp_hub`. |
| `ocp_spokes` | spokes | `acm/update_ocp_spoke` (one cluster at a time by default — see below). |
| `verify` | hub, spokes | `verify_cluster_update` (postflight). |

### Usage

1. Edit the **same inventory file** used for initial deployment:
   - Patch update: bump `ocp_patch_version`.
   - Minor update: bump `openshift_version` and `ocp_patch_version` together.
     OpenShift does not support skipping a minor version — if jumping more than
     one minor, run the whole playbook once per minor, landing on that minor's
     latest supported z-stream each time, same as a normal OCP upgrade path.
   - Operator update: edit `disconnected.operators[].channels` (bump
     `min_version`/`max_version`, or add a new channel) for the operator(s) being
     updated. If the operator is ArgoCD-managed (ACM, ODF, MCO, Quay — see
     `apps_install_*` in CLAUDE.md), also push the target channel's branch to
     that component's `gitops-install-*` repo and bump its matching
     `*_git_repo_revision` in inventory — `disconnected.operators[].channels`
     alone only controls what's mirrored into the catalog, it does not move
     the live Subscription (confirmed live: a channel bump that isn't also
     backed by a `gitops` phase run leaves the old Subscription pinned to a
     channel no longer present in the new catalog, `ResolutionFailed` with no
     InstallPlan ever created).
2. Run the full playbook, or scope it:
   ```bash
   ansible-playbook disconnected-update.yaml -i inventory-disconnected.yaml --tags mirror,catalog,gitops,operators
   # ... verify operators landed, then:
   ansible-playbook disconnected-update.yaml -i inventory-disconnected.yaml --tags ocp_hub
   ansible-playbook disconnected-update.yaml -i inventory-disconnected.yaml --tags ocp_spokes --limit managed-cluster-3
   ```
3. Always upgrade the hub before spokes (the default play order already does
   this) — ACM/MCE/Hive on the hub must be at or above the version it's managing.

### Notes

- This playbook assumes `migrate_mirror` has already run against the target
  environment (Quay on hub is the live mirror). It does not touch the jumphost.
- `mirror_update_content` mirrors into the **same** Quay org/registry — it does
  not create new catalog versions side-by-side. Re-running `--tags mirror` with
  the same inventory values is a safe no-op (same idempotency pattern as
  `mirror_ocp_content`/`remirror_to_quay`: a version+image sentinel check).
- Operator upgrades beyond a single channel step, or cross-channel moves, follow
  whatever the operator's own OLM channel/replaces graph allows.
- For ArgoCD-managed operators (ACM, ODF, MCO, Quay) the `gitops` phase now
  does change the live Subscription channel, by patching each ArgoCD
  Application's `targetRevision` (defined in the external `gitops-install-*`
  repos per CLAUDE.md's ArgoCD-first Day 2 pattern) to the inventory's
  `*_git_repo_revision`. For any other operator mirrored via
  `disconnected.operators[]` but not ArgoCD-managed, this playbook only
  mirrors content and approves pending `InstallPlan`s — it does not touch that
  Subscription's channel at all, so moving it is a manual `oc patch`/GitOps
  change outside this repo.
- `approve_install_plans` also now hard-fails if any Subscription reports
  `ResolutionFailed=True` (e.g. its pinned channel no longer exists in the
  freshly mirrored catalog) — previously this state passed both of its checks
  silently, since `status.state` never reaches `UpgradePending`/`UpgradeFailed`
  for a Subscription that can't resolve a channel step at all.

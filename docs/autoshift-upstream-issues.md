# Proposed issues for auto-shift/autoshiftv2

Found while adding the RHOAI MaaS policies on the `rhoai-maas` branch. Each is
reproducible from a clean clone and verified against the source, not inferred.
Ordered by how early a new contributor hits them.

**Status (2026-12-15).** Live state is on GitHub; these tables are a snapshot. 36 PRs opened: 31
merged, 2 closed, 3 open. All three pass CI. #366 and #326 wait on the maintainer's re-review; #436
has review changes to make.

Open PRs:

| PR | Subject | State |
|---|---|---|
| #436 | openshift-gitops: stop when `acm-cli-downloads` is missing instead of rendering an empty image | Opened 2026-12-13. The maintainer reviewed it on 2026-12-14 ("the right fix") and asked for two changes before merge, both also raised by CodeRabbit: (1) a `customMessage.noncompliant` filter on `gitops-systems-argocd-instance`, because the ~43 KB template's dump pushes the `fail` text past the 4096-byte cut; (2) a bounded loop for the second `acm-cli-downloads` wait in the script `generate-bootstrap-installer.sh` writes, which loops forever if the Deployment never appears. Two nits: drop a sentence in `docs/quickstart.md` that describes past behavior, and split the one-line `if ... fail ... end`. All four done in `52deb48b` on 2026-12-15; reply posted |
| #366 | mcp-gateway policy (Connectivity Link 1.5) | Open. The maintainer tested it on 2026-12-07 and found two problems, both fixed in `1b0773b3` on 2026-12-14: the AuthPolicy now sends `x-mcp-authorized` with the nested `allowed-capabilities` claim the Connectivity Link 1.5 broker reads, and a `<name>-options` ConfigMap makes the Gateway Service ClusterIP. Retested on a fresh OpenShift 4.22.18 hub with Connectivity Link 1.5.1 and reported on the PR. Waiting on re-review |
| #326 | acm-bootstrap: wait for the MultiClusterHub webhook | Open, changes requested 2026-12-07 (the hook's Role lacked `get` on core `endpoints`). Fixed in `af6653aa` on 2026-12-14: the Role grants `get` on the one Endpoints object, and the script stops at once with a clear message if the read is forbidden. Waiting on re-review. Live check posted 2026-12-15: on a hub with ACM already running, the hook exits 0, stops at once when the Role lacks `endpoints`, and times out with recovery steps when the webhook never serves. Fixes #281 |

Merged since the 2026-12-04 status: #316 (connectivity-link) and #414 (version pins keep their own
entry's channel, which closed #336), both on 2026-12-07; #437 (connectivity-link creates the
`openshift-default` GatewayClass before the operator) on 2026-12-14. The Connectivity Link 1.5 behavior
behind #437 is filed in Jira.

Issues filed:

| Issue | Subject | State | Fixed by |
|---|---|---|---|
| #276 | `GOTOOLCHAIN=local` blocks the validation suite | Closed | PR #294 (merged) |
| #277 | Scaffolders omit `placementBindingDefaults` | Closed | PR #310 (merged) |
| #278 | Scaffolded policy names over 40 characters | Closed | PR #311 (merged) |
| #279 | `--dependency` doubles the `policy-` prefix | Closed | PR #312 (merged) |
| #280 | `generate-policy.sh` creates no README | Closed | PR #313 (merged) |
| #281 | MultiClusterHub hook races the operator webhook | Open | PR #326 (open; the 2026-12-07 change request, a missing `endpoints` permission in the hook's Role, fixed 2026-12-14; waiting on re-review) |
| #282 | AWS node policies reconstruct the subnet | Closed | PR #325 (merged 2026-12-01) |
| #283 | GPU operator OperatorGroup | Closed, not planned | Not an upstream bug: the policy was not upstream. Folded into PR #323 |
| #284 | infra-nodes reads an AWS-only field | Closed | PR #309 (merged 2026-11-23) |
| #285 | ACM shadows the machine short names | Closed | PR #308 (merged) |
| #287 | NFD labels PCI devices by class | Closed 2026-11-18 (by us, citing #303) | Fixed by the maintainer in #303 (vendor labels by default); PR #324 adds rules keyed by name. Our PR #291 was closed as superseded |
| #288 | disconnected-mirror `musthave` on lists | Closed | PR #292 (merged) |
| #289 | `mustonlyhave` does not strip metadata on adoption | Closed | PR #293 (merged) |
| #290 | `adopt` activates every policy at once | Open | Design request, no PR |
| #321 | Harness: synthetic config overrides leak into the hub config | Closed | PR #322 (merged) |
| #336 | `generate-imageset-config.sh` mirrors only channel heads, so pinned operators cannot install disconnected | Closed 2026-12-07 | PR #347 (closed 2026-12-03; its commits landed on main inside #348's squash merge) and PR #414 (merged 2026-12-07; a pin no longer takes the wrong channel when one values file has two entries on different channels) |
| #337 | Disconnected mirrors miss the Service Mesh 3 version the ingress operator installs for Gateway API | Closed 2026-12-01 | PR #348 (merged 2026-12-01). Premise corrected 2026-11-19: the ingress operator runs istiod itself, the image is in the bundle `GATEWAY_API_OPERATOR_VERSION` names |
| #349 | `_example.yaml` pins `trident-operator.v25.06.0`, absent from the v4.22 certified catalog | Closed 2026-11-19 | PR #350 (merged 2026-11-19) pins v26.6.2. The scheduled channel-update script never lists trident; separately it exits silently when pointed at `_example.yaml` alone (greedy colon parse of `openshift-version`) |

Policy PRs for the RHOAI MaaS stack, reshaped to the maintainer's conventions (a `config.<component>`
section merged over a base spec; applicability in placement predicates; readiness checks that call
`fail` rather than render empty and report Compliant):

| PR | Policy | State |
|---|---|---|
| #315 | leader-worker-set | Merged 2026-12-01 |
| #316 | connectivity-link | Merged 2026-12-07 |
| #317 | gpu-nodes | Merged 2026-12-01 |
| #323 | nvidia-gpu-operator (replaces #83 at the maintainer's request) | Merged 2026-11-23 |
| #324 | node-feature-discovery: `nodeFeatureRules` keyed by name | Merged 2026-11-23 |
| #327 | cluster-autoscaler | Merged 2026-12-01 |
| #366 | mcp-gateway | Open; #316 merged under it. Maintainer test findings from 2026-12-07 fixed 2026-12-14; waiting on re-review (see Open PRs above) |

openshift-lightspeed went upstream as #331 and mcp-gateway as #366, so the superseded fork branches
`pr/openshift-lightspeed` and `pr/mcp-gateway` were deleted on 2026-12-15.

Not yet submitted (fork branches with no upstream PR). On 2026-12-13 each had `main` merged in,
passed `make test` and Vale (0 errors, 0 warnings), and was pushed to the fork:

| Branch | Content | Notes |
|---|---|---|
| `pr/openshift-ai` | openshift-ai policy, mirroring cert-manager, with the disconnected prerequisites | First in the dependency chain |
| `pr/openshift-ai-maas` | MaaS settings in `config.openshift-ai-maas`: opt-in telemetry and maas-api HA | Needs openshift-ai |
| `pr/openshift-ai-models` | openshift-ai-models policy | Needs openshift-ai-maas |
| `pr/model-egress` | model-egress policy | After the three above |
| `pr/openshell-operators` | The OLM operators OpenShell depends on | Independent |
| `pr/adding-a-platform-docs` | Docs: how to add a platform | Independent |
| `pr/acs-crs-job` | advanced-cluster-security: the CRS Job waits for Central's Deployment and is recreated when its image changes | Independent. Cut from `main` on 2026-12-15; proven on a test hub through RHACS 5.0.1 to 5.0.2 and a fresh 4.11.7 install. On hold |

Could become upstream PRs (on `rhoai-maas` only, or not started):

| Item | State |
|---|---|
| gitops-workloads | On `rhoai-maas`; last in the planned order |
| htpasswd-users, group-rbac | Held: upstream gained htpasswd (#233), project-onboarding (#362) and configVariables (#191), which overlap. Ask the maintainer before reworking |
| rhbk | Overlaps upstream's `feat/keycloak` branch; check before proposing |
| osc (sandboxed containers) | On `rhoai-maas`. Live Kata-on-AWS work found traps a policy must handle: `checkNodeEligibility` needs the `feature.node.kubernetes.io/runtime.kata` label, and a KataConfig delete with no eligible nodes stalls on its finalizer |
| agent-sandbox, open-webui, opencode, hermes-agent | Lab and demo policies; probably too early or too narrow for upstream |
| #327 follow-up | Worker and infra node policies release `spec.replicas` once a MachineAutoscaler manages the MachineSet, using the annotation check proved live on gpu-nodes on 2026-11-19. Unblocked since #309 and #325 merged |
| #290 design | A preview or staged rollout for `adopt`; needs the maintainer's view first |
| ztwim | Stood down in favour of upstream #246 (see below) |

**2026-11-26 updates.** Opened #366 (mcp-gateway), stacked on #316 because it needs the
connectivity-link policy; it adds `gateway.authorinoTLS` (default true) for clusters where Authorino
serves plain gRPC. Review rounds answered with new commits and a plain push:

| PR | Change | Reply |
|---|---|---|
| #325 | mismatch check fails only on security groups the worker lacks or a different subnet; `customMessage`; quoted tags; `TestAWSNodePolicies_ExistingMachineSet` | posted; merged 2026-12-01 |
| #315 | cert-manager prerequisite in README, example and readiness | posted; merged 2026-12-01, readiness rework included |
| #364 | README rollback order | none needed; merged 2026-11-30 |
| #347 | truncated catalog fails; lowest pin by semver; pins stay with their channel | posted; closed 2026-12-03, see the 2026-12-04 status below |
| #348 | three Service Mesh discovery fixes; merged #347 (pin scoping changes one fallback expectation) | posted; merged 2026-12-01 |
| #327 | unplacement wait, scoped cleanup, GPU and infra examples active; storage MachineSets lose their MachineAutoscaler (`mustnothave`) | merged 2026-12-01 |

**2026-12-04 status.** Twelve PRs merged since the last update: #350 (2026-11-19); #309, #323, #324 and
#351 (2026-11-23); #363 (2026-11-25); #364 (2026-11-30); #315, #325, #348, #327 and #317 (2026-12-01).
#347 was closed on 2026-12-03 rather than merged: its three commits reached main inside #348's squash
merge (`TestTruncatedCatalogFails`, `TestPinPrereleaseIsTheLowest` and `TestPinValidatedOnItsOwnChannel`
are on main), and its one remaining CodeRabbit note — a pin taking the wrong channel when one values
file has two entries on different channels — is fixed in the new #414. #316 and #366 both got merges of
`main` and review fixes on 2026-12-03; every CodeRabbit thread on #366 is answered, and #366 carries a
security fix (the `authorinoTLS` condition no longer drops the public AuthPolicy). Re-review is
requested on #316. #326 is still open, mergeable and waiting on review since 2026-11-19. Upstream also
gained project-onboarding (#362), htpasswd (#233) and configVariables (#191), which overlap our
unsubmitted group-rbac and htpasswd-users — ask the maintainer before reworking those.

**mcp-gateway, before its PR (2026-11-25).** The policy was cherry-picked onto `rhoai-maas` from
`wip/mcp-gateway-instance` (`dcc83176`, `b7cb50df`) and enabled on the lab (`e217688e`). Its first
run on a cluster needed three fixes, which the PR must carry:

| Commit | Fix | Why |
|---|---|---|
| `0b3ac91f` | Both listeners plain HTTP on one port; public endpoint through an edge Route | The controller matches a registration to the extension by the listener port its route attaches to. A public 443 listener and server routes on 8080 left every `MCPServerRegistration` NotReady. The install docs mix listener ports without saying so |
| `4ea23a95` | `EnvoyFilter <name>-authn-ssl`: TLS from the gateway to Authorino | RHOAI turns on TLS for Authorino's gRPC port and patches only the MaaS gateway, so every authenticated request on any other gateway returned 500 (reported in Jira) |
| `3194709e` | `publicHost` on the `MCPGatewayExtension` | With a hostname-less listener the extension is not Ready, no router EnvoyFilter is written, and every `tools/call` fails at the broker |

The controller bug seen on the way (the router EnvoyFilter kept the old port 443) is filed in Jira.
The Wasm load race was also seen on a newly created gateway, not only after a resume (reported to the existing Jira issue).
Still open: the broker lists none of the RHOKP server's tools (`rhokp-mcp` README).

How these PRs are updated: review changes go on top as new signed commits and a plain push, never a
rebase and force-push. The maintainer merges `main` into PR branches from GitHub, and a force-push
would discard that.

`policies/stable/ztwim` is **excluded from the split**. Upstream
[PR #246](https://github.com/auto-shift/autoshiftv2/pull/246) implements the
same operator in 44 files and ~4,900 lines — SPIRE config, CNPG datastore,
federation, nested hub/spoke, 8 placements, 7 test policies. Ours is 5 files
that install the Subscription and nothing else: no instance CR, so on a real
cluster it installs an operator that does nothing. We never enabled it, and
nothing else references it. Commented on #246 to say we are standing down,
noting that our subscription block came out byte-identical to theirs
independently.

**Issue 10 is NOT filable as written**, and neither was
[#283](https://github.com/auto-shift/autoshiftv2/issues/283): both are against
`policies/certified/nvidia-gpu-operator`, a directory that does not exist
upstream. They are findings about a policy we are contributing, not bugs in
upstream code, and belong in that PR's description. #283 needs withdrawing.

Issues 2–5 are all in the two scaffolders, and all share a shape: the generator
produces a directory that the repository's own validators then reject, so the
first signal is a failing `make test` rather than anything at generation time.

---

## 1. `GOTOOLCHAIN=local` stops a fresh clone building the validation suite

**Type:** docs · **Fix ready:** yes

`tools/go.mod` pins an exact Go version. If the installed Go is older and
`GOTOOLCHAIN=local` is set, Go refuses to fetch the pinned toolchain and
nothing can run:

```
go: go.mod requires go >= 1.26.9 (running go 1.26.8; GOTOOLCHAIN=local)
```

Go's own default is `auto`, which downloads exactly the pinned version and
leaves the system installation alone. Some distributions and corporate images
set `local`. The developer guide says the Go version "comes from
`tools/go.mod`", which is true but does not warn that an environment setting
can prevent Go acting on it — so the failure reads as a missing dependency.

It blocks `make install-policy-generator` too, since that shells out to
`go install`.

**Suggested fix:** note it in the developer guide prerequisites and in the
`AGENTS.md` toolchain table. A patch doing exactly that is available and fits
inside the existing `AGENTS.md` 200-line budget.

---

## 2. Scaffolder omits `placementBindingDefaults`, so adding a second policy breaks rendering

**Type:** bug · **File:** `scripts/generate-operator-policy.sh`, `scripts/generate-policy.sh`

Neither generator emits `placementBindingDefaults`, and neither does any
template under `scripts/templates/`. That is fine for the single-policy
directory they produce. It stops being fine as soon as a second policy shares
`placement.yaml` — which the generated README explicitly tells you to do
("Add further CRs as new `policies[]` entries"):

```
error generating policies from the PolicyGenerator file '...':
placementBindingDefaults.name must be set but is empty
(multiple policies or policy sets were found for the PlacementBinding to
placement placement-policy-<name>-operator-install)
```

`policies/stable/cert-manager` sets it by hand
(`name: binding-policy-cert-manager`), so the convention exists — the
scaffolder just does not follow it.

**Reproduce:** scaffold any operator policy, add a second entry under
`policies:` reusing the same placement, run `make test`.

**Suggested fix:** emit `placementBindingDefaults.name: binding-<component>`
in the generated `policy-generator-config.yaml`. It is harmless with one
policy and correct with several.

---

## 3. Scaffolder generates policy names that fail the repository's own 40-character limit

**Type:** bug · **File:** `scripts/generate-operator-policy.sh`

The generator composes `policy-<component>-operator-install` with no length
check — `grep -ci '40\|length\|too long'` over the script returns 0. Any
component name of 18 characters or more therefore produces a policy the
validator rejects:

```
policy-leader-worker-set-operator-install      41
policy-nvidia-gpu-operator-operator-install    43
policy-openshift-lightspeed-operator-install   44
```

```
policy names: 227 checked across 64 files, 4 over 40 characters
```

The repository already solves this by abbreviating — `acs`, `virt`, `nfd`,
`rhtas` — but nothing surfaces that convention until the gate fails, and the
abbreviation has to be applied by hand across
`policy-generator-config.yaml`, `placement.yaml` and the README.

Note `nvidia-gpu-operator` also shows a second-order bug: the generator
appends `-operator-install` to a component name already ending in `-operator`,
yielding `policy-nvidia-gpu-operator-operator-install`.

**Suggested fix:** fail at generation time with the measured length and a
pointer to the abbreviation convention. Optionally accept an explicit
`--policy-name` so the directory can stay descriptive while the policy name
stays short.

---

## 4. `--dependency` prepends `policy-` unconditionally, so the obvious input is wrong

**Type:** bug · **File:** `scripts/generate-policy.sh:350`

```bash
echo "      - name: policy-${dep}"
```

Passing the dependency's actual name — which is what the `--dependency` flag
reads as asking for, and what you have in front of you from the policy you are
depending on — produces a name that cannot resolve:

```bash
./scripts/generate-policy.sh foo --dependency policy-openshift-ai-maas
#   dependencies:
#     - name: policy-policy-openshift-ai-maas
```

Nothing rejects this at generation time, and the dangling dependency is easy
to miss in review.

**Suggested fix:** strip a leading `policy-` if present, or validate and error.
`--help` currently gives no indication which form is expected.

---

## 5. `generate-policy.sh` creates no README, but a ratchet requires one

**Type:** bug · **Files:** `scripts/generate-policy.sh`, `tools/internal/resolver/policy_structure_test.go`

`generate-operator-policy.sh` writes a `README.md`. `generate-policy.sh` does
not — it contains no reference to README at all. But `policy_structure_test`
enforces a ratchet on directories lacking one:

```
policy structure: 0 evaluationInterval violations,
30 directories without a README (limit 28)
```

So scaffolding two configuration policies with the supported tool breaks the
build, and the error names every pre-existing offender rather than the two you
just added. `AGENTS.md` does say "New policy directories need a `README.md`",
but the generator that should implement that is the one that does not.

**Suggested fix:** have `generate-policy.sh` emit the same README skeleton as
the operator generator. Separately, consider having the ratchet report only
directories added since the baseline — the current message buries the two
relevant paths in a list of 30.

---

# Not yet filed

Three defects in the GPU path, all found on a live OpenShift 4.22 cluster
rather than by reading source. They share a shape worth stating once: **each
leaves a cluster that looks healthy and reports Compliant while doing
nothing.** No policy fails, no operator reports an error, and the only visible
symptom is the absence of something.

Taken together they mean the GPU path could not have worked on any cluster.
Fixing one only exposes the next.

## 10. NVIDIA ClusterPolicy sets fields the installed CRD does not define

**Type:** bug · **File:** `policies/certified/nvidia-gpu-operator/manifests/cluster-policy/cluster-policy.yaml` · **Fix ready:** yes

The manifest sets five fields that do not exist in the ClusterPolicy CRD
shipped by `gpu-operator-certified` v25.3 — the channel this policy's own
`manifests/operator-install/kustomization.yaml` defaults to. The API server
rejects the whole object on the first unknown field:

```
ClusterPolicy in version "v1" cannot be handled as a ClusterPolicy:
strict decoding error: unknown field "spec.cdi.nriPluginEnabled",
unknown field "spec.driver.licensingConfig.secretName",
unknown field "spec.kataSandboxDevicePlugin", unknown field "spec.mps",
unknown field "spec.sandboxWorkloads.mode"
```

The policy surfaces this as:

```
clusterpolicies [gpu-cluster-policy] is missing, and cannot be created
```

which reads as an ordering or permissions problem rather than a schema
mismatch against the operator version the policy just installed.

All five fields were inert: two were set to their defaults, one sat under
`sandboxWorkloads.enabled: false`, and `mps` and `kataSandboxDevicePlugin`
have no equivalent in the installed CRD at all. Removing them changes no
behaviour.

**Reproduce:** enable `nvidia-gpu-operator` on any cluster and look for the
ClusterPolicy. Verified with a server-side dry run on 4.22 against v25.3.4.

**Suggested fix:** remove the five fields, or pin a channel whose CRD defines
them. Worth a check that the manifest and the default channel are tested
together, since nothing currently catches the pair drifting apart.

## 11. NFD labels PCI devices by class, so the GPU operator never sees a GPU node

**Type:** bug · **File:** `policies/stable/node-feature-discovery/manifests/node-feature-discovery-instance.yaml` · **Fix ready:** yes

The NodeFeatureDiscovery instance sets:

```yaml
        pci:
          deviceLabelFields:
            - "class"
```

That produces `feature.node.kubernetes.io/pci-0300.present` and
`pci-0302.present`. The NVIDIA GPU operator gates every one of its operands on
`feature.node.kubernetes.io/pci-10de.present`, where `10de` is NVIDIA's PCI
vendor ID, and class labelling never produces it.

The result is a GPU operator that installs cleanly, reports no error, and
creates no daemonsets at all — no driver, no container toolkit, no device
plugin. The node is Ready, the MachineSet is satisfied, the operator pod is
Running, and the node advertises no `nvidia.com/gpu`.

Red Hat documents `"vendor"` for exactly this
([solution 7128119](https://access.redhat.com/solutions/7128119)).

This is the more serious of the two, because it spans policies: the
`node-feature-discovery` policy makes the `nvidia-gpu-operator` policy
unusable, and the two are shipped together in the same repository.

**Reproduce:** enable both policies on a cluster with an NVIDIA GPU node.
Observed with 67 NFD labels present and `pci-10de.present` absent.

**Suggested fix:** set `deviceLabelFields: ["vendor"]`. Note the same Red Hat
solution warns against adding `"device"` alongside it — that switches the
label to `pci-10de-<deviceid>.present`, which terminates an in-flight driver
rollout and zeroes `nvidia.com/gpu`. A `NodeFeatureRule` is the supported way
to get device IDs.

## 12. Adopting a cluster activates every enabled policy at once, irreversibly

**Type:** enhancement · **Fix ready:** no

Adding a cluster to a clusterset activates every policy enabled in that
clusterset's values file simultaneously. The shipped `hub.yaml` has 59 labels
set to `true`, so adoption installs ACS, AAP, Quay, GitLab, compliance, the
full logging and tracing stack, service mesh, dev-hub, dev-spaces and
pipelines in parallel.

On a three-worker cluster that produced 99% of allocatable CPU requested on
every worker, roughly 270 running pods, and an etcd database at a 545 MB
high-water mark against a 4 vCPU / 16 GiB control plane — whose
[documented baseline](https://access.redhat.com/articles/7132959) covers "up
to approximately 250 MiB and low load".

The cluster then failed in a way that named none of this: API server
timeouts, a crash-looping `ovnkube-controller` unable to write a node
annotation, nodes NotReady reporting no CNI configuration, and a stalled
MachineConfig roll.

Because policies use `pruneObjectBehavior: None`, **this cannot be undone by
editing values.** Setting a label back to `false` stops reconciliation without
uninstalling the operator, its namespace, its CRDs or its webhooks. One
orphaned validating webhook whose pods could no longer be scheduled failed
closed and blocked `oc exec` cluster-wide. The cluster was rebuilt; repairing
it by hand was judged slower and less certain.

**Suggested fix:** no strong opinion on the mechanism, but some combination of:
ship a smaller default `hub.yaml`; have `adopt` print what it is about to
activate and require confirmation; document that adoption is effectively
one-way; or support staged activation so capability can be added in batches.

The underlying behaviour is reasonable. What is missing is that nothing warns
the operator of the cluster that a single label change is about to install
twenty operators, and that there is no path back.

---

## 13. Shipped policies use `musthave` on configurable object lists, which the project's own docs say is wrong

**Type:** bug · **Fix ready:** for our policy, yes — upstream instance not fixed

`docs/policy-behavior.md` states the rule plainly:

> **`musthave` merges into lists, it never replaces them.** Changing the value
> of an entry in an object list leaves both the old entry and the new one in
> place, and the policy still reports Compliant. This silently defeats
> configuration changes that look correct in git. When the desired state has to
> override an existing list entry, use `mustonlyhave`.

Shipped policies do not follow it. We hit this in our own policy first —
raising a rate limit from 100 to 50000 produced a live object carrying both
values while the policy reported Compliant — and fixed it with
`mustonlyhave`. Then the same shape turned up upstream.

**`policies/stable/disconnected-mirror/manifests/image-digest-mirror-set.yaml`**
builds `spec.imageDigestMirrors` by ranging over a configured list of mirrors,
under `complianceType: musthave`:

```yaml
  - complianceType: musthave
    objectDefinition:
      kind: ImageDigestMirrorSet
      metadata:
        name: autoshift-disconnected-mirrors
      spec:
        imageDigestMirrors:
        {{hub range $_, $entry := $mirrors hub}}
          - source: {{hub $source hub}}
            mirrors:
              - '{{hub $mirrorLoc hub}}'
        {{hub end hub}}
```

The `ImageContentSourcePolicy` branch in the same file has the identical
shape, as does `workload-partitioning/manifests/performance-profile.yaml` for
its hugepages list.

**Why this one matters more than ours.** Changing a mirror host, correcting a
path, or removing a decommissioned mirror leaves the old entry in the live
`ImageDigestMirrorSet` permanently. On a disconnected cluster that means pulls
keep being redirected to a registry that may no longer exist, and the only
signal is the pull failure — the policy reports Compliant, `oc get policy`
is clean, and the git history shows the mirror was removed. Combined with
`pruneObjectBehavior: None`, nothing ever removes it.

**Reproduce:**
1. Configure one mirror, let it reconcile, confirm the `ImageDigestMirrorSet`.
2. Change the mirror's `source` or `mirror` value in the values file.
3. Re-render and sync. The live object has both entries; the policy is
   Compliant.

**Suggested fix:** `mustonlyhave` on any object template whose body writes a
templated list. A lint for it is plausible — the validation suite already
parses these files, and "`complianceType: musthave` on an object containing a
`range` that emits list entries" is a mechanical check. That would turn a
documented footgun into a build failure, which is the pattern the repo already
uses for policy names and the label contract.

---

## Context

These came out of adding seven policies for RHOAI Models-as-a-Service
(`leader-worker-set`, `nvidia-gpu-operator`, `connectivity-link`,
`openshift-ai`, `openshift-ai-maas`, `openshift-ai-models`,
`openshift-lightspeed`). Every one was scaffolded with the supported
generators per `AGENTS.md`, and every one hit at least two of the issues
above before `make test` would pass.

Nothing here is a disagreement with the design. The validators are strict in
the right ways — the gate caught a real would-be-silent bug in our own work,
where a `ConfigurationPolicy` naming a not-yet-installed CRD reports Compliant
while doing nothing. The gap is that the scaffolders do not yet know what the
validators know.

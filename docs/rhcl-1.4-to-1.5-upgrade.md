# Upgrading Red Hat Connectivity Link 1.4.x to 1.5.x under OpenShift AI MaaS

What the official documentation says about upgrading Red Hat Connectivity Link (RHCL) from 1.4.x to
1.5.x, what it leaves out, and what we know from the RHCL 1.5 operator bundle. Context: Red Hat
OpenShift AI (RHOAI) 3.5.2 with Models-as-a-Service (MaaS) on RHCL 1.4.x, upgraded to 1.5.x although
MaaS 3.5 documents RHCL 1.4.x.

Sources: RHCL 1.5 documentation read through the Red Hat Offline Knowledge Portal (RHOKP image of
2026-11-11) on 2026-11-12; the RHCL 1.5.0 operator bundle and catalog, read on 2026-11-08
(`docs/jira-drafts/mcp-gateway-on-rhcl-1.5-findings.md`). Not yet checked on the live cluster (see the
last section).

## Short answer

The RHCL 1.5 *Upgrade* guide documents the upgrade, but only as "set the channel to `stable` and
approve", and the catalog shows that cannot reach 1.5 (see the upgrade path below). It does not explain that 1.5 changes how Authorino, Limitador and the DNS operator are
installed, what happens to their 1.4 subscriptions, or how this interacts with RHOAI MaaS. No document
covers upgrading RHCL underneath RHOAI MaaS 3.5.

## What the documentation says

*Upgrade, Red Hat Connectivity Link 1.5*, §1.2 "Update Connectivity Link with the OpenShift Container
Platform web console" and §1.3 "Update Connectivity Link with the web console"
(https://access.redhat.com/documentation/en-us/red_hat_connectivity_link/1.5/html-single/upgrade/index):

- "You can update from Connectivity Link 1.4.x to Connectivity Link 1.5 by using the OpenShift
  Container Platform web console."
- Prerequisite: "You already have Connectivity Link 1.4.x installed on OpenShift Container Platform
  4.19 or later."
- Procedure: Ecosystem → Installed Operators → Red Hat Connectivity Link; "Ensure that the Update
  channel is set to `stable`." With Automatic approval the update installs immediately; with Manual,
  click Install. "Verify that Connectivity Link 1.5 is installed and that your deployment is up and
  running."
- Important note: on OpenShift 4.19 or later, Gateway API CRDs carried over from an earlier OpenShift
  version must exactly match the Gateway API version that OpenShift supports.

Supported configurations (same guide, §1.1):

| | RHCL 1.5 | RHCL 1.4 |
|---|---|---|
| OpenShift Container Platform | 4.22, 4.21, 4.20 | 4.22, 4.21, 4.20, 4.19 |
| OpenShift Service Mesh | 3.4 | 3.3, 3.4 |
| cert-manager Operator | 1.20 | 1.19 |
| Red Hat build of Keycloak | 26.8 | 26.6 |

Release notes (*Release notes, RHCL 1.5*): RHSA-2026:88203; MCP gateway 1.0 is Generally Available;
disconnected installation and GRPCRoute policy attachment are GA; the Extension SDK is Technology
Preview. The only known issues listed are a Limitador Redis first-request issue (CONNLINK-856) and an
IBM Power / LinuxONE rate-limiting issue. Nothing about upgrades.

The 1.4 guide (*Update Red Hat Connectivity Link 1.4*) adds: 1.4.0 is deprecated; use 1.4.1 or later.

## What the documentation leaves out

| Gap | What we know |
|---|---|
| **How Authorino, Limitador and the DNS operator change** | In 1.4 they are separate OLM operators that `rhcl-operator` pulls in as dependencies (`olm.package.required` on authorino, dns and limitador in every 1.4.x bundle). The 1.5.0 bundle declares **no** OLM dependencies. Instead its `KuadrantControlPlane` resource ("The operator auto-creates a singleton named "default" once at manager startup. Every resource the deployer applies (except CRDs) is owned by this CR") deploys and owns the component operators, and the MCP gateway controller, directly. The upgrade guide does not mention this |
| **What happens to the 1.4 component subscriptions and CSVs** | Undocumented. Upstream Kuadrant code (`migrateMCPGateway`, on `main` / v1.6.0) removes the old standalone MCP gateway Subscription and CSV, but only in namespace `mcp-system`, and its own comment says that deletion currently fails with Forbidden. Whether RHCL 1.5.0 includes any of this clean-up is unconfirmed. Nothing is documented for the Authorino, Limitador or DNS operator subscriptions |
| **The install guide contradicts itself** | *Install Connectivity Link 1.5* §1.1 (web console) says to verify that the Authorino, DNS and Limitador Operators appear under Installed Operators, which is 1.4 behaviour. §1.2 (CLI) shows them only as deployments (`authorino-operator-controller-manager`, `dns-operator-controller-manager`, `limitador-operator-controller-manager`, `kuadrant-operator-controller-manager`) |
| **Which channel** | The 1.5 upgrade and install guides both say `stable` (install: "Update Channel: stable, Version: 1.5.0"). On 2026-11-08 the catalog's `stable` channel still pointed to 1.4.3 and 1.5.0 was only on `stable-1.5`. The catalog may have changed since; check `oc get packagemanifest rhcl-operator -n openshift-marketplace` before relying on `stable` |
| **The 1.4 Technology Preview MCP gateway** | If the separate `mcp-gateway` Operator (0.7.x, `v1alpha1` only) was installed on 1.4, the 1.5 docs do not say how to move off it. Open in CONNLINK-1973; the RHCL install chapter problem is OSDOCS-24091. Do not run both; RHCL 1.5 serves only `mcp.kuadrant.io/v1` |
| **RHOAI MaaS on top** | MaaS 3.5 documentation requires RHCL 1.4.x ("Kuadrant v1.4.2 or later"). No support statement exists for 1.5 with RHOAI 3.5 MaaS: RHAI-135894 asks for that decision. RHAI-135893 reports MaaS API keys returning 500 on RHCL 1.5 because Authorino's serving certificate is never issued (workaround in the ticket). RHAI-135519 proposes recommending RHCL 1.5 for RHOAI 3.6 |
| **Resource limits** | On our cluster the RHCL 1.5 `mcp-gateway-controller` crash-loops at its shipped 200m / 256Mi limits, and the operator reverts manual changes. CONNLINK-1878 is the same pattern for the Kuadrant operator. Not upgrade-specific, but it shows up right after moving to 1.5 |

## The upgrade path in the catalog (redhat-operator-index v4.22, read 2026-11-12)

| Channel | Bundles | Upgrade edges |
|---|---|---|
| `stable` (package default) | 1.4.0 → 1.4.1 → 1.4.2 → **1.4.3** | `replaces` chain; ends at 1.4.3 |
| `stable-1.4` | 1.4.3 → **1.4.4** | 1.4.4 replaces 1.4.3 |
| `stable-1.5` | **1.5.0** only | `skipRange: >=1.4.4 <1.5.0`: OLM upgrades to 1.5.0 **only from 1.4.4** |

So the working path from a typical 1.4 install is:

1. On `stable` at 1.4.3: change the Subscription channel to `stable-1.4` and let OLM install 1.4.4.
2. Change the channel to `stable-1.5`; OLM replaces 1.4.4 with 1.5.0.

**This contradicts the upgrade guide**, which says to set the channel to `stable`: `stable` never
reaches 1.5 (as of this catalog). A 1.4.0 to 1.4.3 install that switches straight to `stable-1.5` has
no upgrade edge to 1.5.0 and stays where it is. Filed as OSDOCS-24594 (2026-11-16).

## What happens to Authorino, Limitador and the DNS operator

| | RHCL 1.4.x | RHCL 1.5.0 |
|---|---|---|
| How the components are installed | Separate OLM operators, pulled in as `olm.package.required` dependencies at **exact** versions | Deployed by `rhcl-operator` itself through `KuadrantControlPlane default`; no OLM dependencies |
| 1.4.4 pins | `authorino-operator` 1.4.4, `dns-operator` 1.4.3, `limitador-operator` 1.4.3 | — |
| MCP gateway | Separate `mcp-gateway` package, channel `preview`, 0.7.x, `v1alpha1` only | Built in, `mcp.kuadrant.io/v1`, GA |

On the upgrade, OLM does not remove the old dependency operators. The 1.5 operator is expected to adopt
them: upstream `Kuadrant/kuadrant-operator` v1.6.0, where the consolidation landed (commits of
2026-08-18 to 08-26), has `internal/controlplane/olm_cleanup.go`, a one-time migration that runs in the
operator's own namespace. For each of `dns-operator`, `authorino-operator` and `limitador-operator` it
removes OLM ownership from the component's Deployment (and CRDs, and the DNS operator's ConfigMap) so
they survive, then deletes that component's Subscription and CSV. For the old standalone MCP gateway it
looks only in namespace `mcp-system`. Its own header says to remove it "after 2-3 releases", so
skipping releases later may lose it.

Not yet confirmed: that RHCL 1.5.0's build includes this migration (it matches upstream v1.6, not
v1.5.x, which lacks the file), and how it behaves when the old operators are in a different namespace
from `rhcl-operator`. The cluster check below answers both.

## How the RHOAI 3.5.2 MaaS ImageSetConfiguration changes

oc-mirror v2 does not resolve OLM dependencies, so every package OLM would pull in must be listed.

**RHCL 1.4 (what MaaS 3.5 documents):**

```yaml
mirror:
  operators:
    - catalog: registry.redhat.io/redhat/redhat-operator-index:v4.22
      packages:
        - name: rhcl-operator
          defaultChannel: stable-1.4        # only if stable-1.4 is the channel you filter to
          channels:
            - name: stable-1.4              # head 1.4.4; or stable, head 1.4.3
        # Required by rhcl-operator 1.4.4 at these exact versions:
        - name: authorino-operator
          channels:
            - name: stable
              minVersion: 1.4.4
              maxVersion: 1.4.4
        - name: dns-operator
          channels:
            - name: stable
              minVersion: 1.4.3
              maxVersion: 1.4.3
        - name: limitador-operator
          channels:
            - name: stable
              minVersion: 1.4.3
              maxVersion: 1.4.3
        # Only if you use the MCP gateway on 1.4 (Technology Preview):
        # - name: mcp-gateway
        #   channels: [{name: preview}]
```

For 1.4.3 instead, pin `authorino-operator` 1.4.3, `dns-operator` 1.4.2 and `limitador-operator` 1.4.2.

**RHCL 1.5:**

```yaml
        - name: rhcl-operator
          defaultChannel: stable-1.5        # stable-1.5 is not the package default
          channels:
            - name: stable-1.5              # 1.5.0
```

Nothing else: the component operator images and the MCP gateway images are in `rhcl-operator` 1.5.0's
related images, so mirroring that one package brings them all. One extra mirror-configuration rule: the
gateway's `wasm-shim` image comes from `registry.access.redhat.com/rhcl-1/`, so the cluster's
`ImageDigestMirrorSet` must cover that registry as well as `registry.redhat.io`.

**Upgrading 1.4 to 1.5 in a disconnected cluster:** the mirror has to hold every step of the path at
once: 1.4.4 from `stable-1.4` and its three exact component versions, plus 1.5.0 from `stable-1.5`.
After the upgrade the 1.4 entries can be dropped.

Unchanged by the RHCL version: everything else in `disconnected/imageset-config-rhoai-3.5.2-ocp4.22.yaml`,
including OpenShift Service Mesh 3 pinned to the version the ingress operator installs (3.3.1 on
4.22.18), which the MaaS gateway needs whichever RHCL release runs.

## What to check on the cluster

Still unanswered. On 2026-11-19 these were run on the lab cluster, but it turned out to have been
installed at RHCL 1.5.0 directly (rebuilt 2026-11-09: the CSV, the KuadrantControlPlane, the component
Deployments and the CRDs were all created within the same minute), so it says nothing about an upgrade.
What it does show is the clean 1.5 layout to compare an upgraded cluster against: one Subscription
(`rhcl-operator`, `stable-1.5`), one CSV, the Authorino, Limitador, DNS and MCP gateway Deployments
owned by `KuadrantControlPlane default` with no `olm.owner` label, and the Kuadrant operator itself
owned by the CSV. Answering the upgrade question needs a cluster installed at 1.4.x first. All
read-only:

```bash
# Old 1.4 dependency subscriptions and CSVs: still present after the upgrade?
oc get subscriptions.operators.coreos.com -n openshift-operators \
  -o custom-columns=NAME:.metadata.name,PKG:.spec.name,CHANNEL:.spec.channel,CSV:.status.installedCSV
oc get csv -n openshift-operators | grep -iE 'rhcl|authorino|limitador|dns-operator|mcp'

# Who owns the component deployments: the KuadrantControlPlane (1.5) or an OLM CSV (1.4 leftovers)?
for d in authorino-operator limitador-operator-controller-manager dns-operator-controller-manager \
         kuadrant-operator-controller-manager mcp-gateway-controller; do
  oc get deploy -A --no-headers | awk -v d="$d" '$2 ~ d {print $1, $2}' | while read -r ns n; do
    echo "$ns/$n owner=$(oc get deploy "$n" -n "$ns" -o jsonpath='{.metadata.ownerReferences[*].kind}') \
olm=$(oc get deploy "$n" -n "$ns" -o jsonpath='{.metadata.labels.olm\.owner}')"
  done
done

oc get kuadrantcontrolplane default
oc get packagemanifest rhcl-operator -n openshift-marketplace \
  -o jsonpath='default={.status.defaultChannel}{"\n"}{range .status.channels[*]}{.name} -> {.currentCSV}{"\n"}{end}'
```

If the 1.4 component subscriptions or CSVs remain alongside 1.5's own deployments, that is a
documentation bug for the RHCL upgrade guide (OSDOCS, component Connectivity Link) and a candidate for
`docs/jira-drafts/README.md`.

# 01 :: Add Server to MCE

**Interfaces:** [`00-interfaces.md`](00-interfaces.md) — exact endpoints, payloads and resource bodies
**Animation:** [`../animations/01-add-server-to-mce.html`](../animations/01-add-server-to-mce.html)
**Implementation:** [`add_server_to_mce.py`](https://github.com/team-redbull/workflows/blob/main/workflow_domains/server_lifecycle/add_server_to_mce.py) in `team-redbull/workflows`

| | |
|---|---|
| **Trigger** | The Inventory Controller, for each machine a pool needs ([inventory-controller.md](../inventory-controller.md), AD26), or an operator naming servers |
| **Workflow id** | `add-server-to-mce-<mce>_<infraEnv>_<slot>` for a draw from the pool; `add-server-to-mce-<mce>_<server>` for a named server |
| **Runs on** | The MCE's server-lifecycle queue; the segment-lifecycle queue for the VLAN; the `create-vm` child for a VM |
| **Scope** | Every MCE hub, a Customer MCE or a Seed; bare-metal and VM pools alike (AD29) |
| **Adds** | One Agent per run. A request for N machines starts N runs, one per slot |

---

## 1 :: Purpose

Put one machine into one pool. A pool is one InfraEnv, `<flavor>-<mtl|kv<cpu>>-<zone>`, on one MCE
([naming convention](../naming-convention.md)). The run ends when the machine has booted the
discovery image and registered as an Agent carrying the InfraEnv's labels, ready for a NodePool to
claim.

Bare metal and VMs take the same run (AD29). For a VM pool, the run first builds the VM through its
`create-vm` child, then installs exactly that VM, with no draw from server-scan. A machine that has
served a cluster comes back through `remove-server-from-mce` (AD34), and this run installs it again
from scratch.

---

## 2 :: Inputs

### The request

`POST /workflows/server-lifecycle/add-server-to-mce`

| Field | Required | Notes |
|---|---|---|
| `mce_cluster` | ✅ | The MCE, by cluster name. It selects the worker queue and the inventory VLAN |
| `infra_env` | ✅ | The pool |
| `count` | | A draw from the pool: N runs in parallel, one server each, in free slots. Without `count` or names, one run |
| `server_names` | | Named servers, 1 to 20, one run each. Sent alone, without `count`. Bare-metal pools only |
| `max_health` | | Bare metal: the worst server-scan health tier the run accepts, `HEALTHY` (the default), `WARNING`, `MAJOR` or `CRITICAL`. server-scan hands out the best tier it has first, always with a `HEALTHY` network |
| `namespace` | | Defaults to `inventory` |

A request starts at most 20 runs, across 100 slots per pool.

### Read from the InfraEnv

| What | From |
|---|---|
| Which servers | Its agentLabels: `redbull.io/flavor`, `redbull.io/size`, `redbull.io/site`, `topology.kubernetes.io/zone` |
| Bare metal or VM | `redbull.io/size`: `mtl` for bare metal, `kv<cpu>` for a VM of that size |
| The VLAN | The MCE's inventory segment, from the Segments Manager |
| A VM's flavor, vCPUs, zone and site | Its agentLabels. The site and the lifecycle are the MCE's, read from its name, `ocp4-<lifecycle>-mce-<site>-<id>`, and the run checks that `redbull.io/site` matches it |

---

## 3 :: Preconditions

- The InfraEnv exists on the MCE with its four labels (naming convention §3).
- The MCE has its inventory segment allocated.
- A worker polls the MCE's server-lifecycle queue.
- For a VM pool, the zone has a KV cluster with room, or a standby
  ([kv-capacity-controller.md](../kv-capacity-controller.md)).
- For a VM pool, the MCE's server-lifecycle worker has `KUBEVIRT_BMC_HOST_TEMPLATE`,
  `KUBEVIRT_BMC_USERNAME` and `KUBEVIRT_BMC_PASSWORD`, and the MCE's name follows the naming
  convention.

---

## 4 :: Process flow

### 4.1 Who orders, and how many

The Inventory Controller works out each pool's need, `pending + spares − (free + inFlight)`, and
orders that many runs with `count` (inventory-controller.md, R1). Each run takes one free slot, so
the runs in flight are visible in Temporal by their ids. Every run labels what it creates
`redbull.io/installed-by: <run id>` (AD37); once its Agent exists, the controller counts the machine
once, as a free Agent.

### 4.2 Steps for a bare-metal run

| # | Phase | Runs on | Action | On failure |
|---|---|---|---|---|
| 1 | `resolving-vlan` | Segment-lifecycle queue | Read the MCE's inventory segment by cluster name | Run fails before any server is drawn |
| 2 | `validating-infraenv` | MCE queue | Check that the InfraEnv exists and that its labels name its servers | Run fails before any server is drawn |
| 3 | `acquiring-server` | MCE queue | server-scan allocates one server matching the flavor, size, site and zone, within `max_health`, locks it for this run and live-checks it while locked | Run fails; the controller's next pass orders again |
| 4 | `selecting-server` | MCE queue | Check the server: a usable name, a known BMC, no BareMetalHost yet. Its two bond NICs come from server-scan | Lock returned, run fails with the reason |
| 5 | `checking-nmstateconfig` | MCE queue | Replace an NMStateConfig under the server's name that differs from this install | |
| 6 | `registering-pxe-boot` | MCE queue | **IPMI only.** Map both bond MACs to the InfraEnv's boot entry, `<mce>/<infraenv>.ipxe`, on the site's PXE VM, before the BareMetalHost exists | Run fails |
| 7 | `creating-nmstateconfig`, `publishing-pxe-boot` | MCE queue | **IPMI only.** Write the NMStateConfig first, wait up to 10 minutes for a discovery image that includes it, then publish its iPXE script as the boot entry | Rolled back, run fails |
| 8 | `creating-secret`, `creating-baremetalhost`, `creating-nmstateconfig` | MCE queue | Write the BMC Secret, and the BareMetalHost and NMStateConfig, both named after the server, each labelled `redbull.io/installed-by` with the run's id | |
| 9 | `awaiting-agent` | MCE queue | Wait up to an hour for the Agent. It registers with the InfraEnv's labels | Rolled back (§5) |
| 10 | `holding-server`, `awaiting-server-scan`, `releasing-lock` | MCE queue | Extend the lock to a day, read server-scan every 5 minutes, and release the lock once server-scan shows the server installed. A lock still held after the day expires, and the run completes | |

### 4.3 Steps for a VM run (AD29)

An InfraEnv labelled `redbull.io/size: kv<cpu>` gets one VM the run has made, with no draw from
server-scan.

| # | Phase | Runs on | Action | On failure |
|---|---|---|---|---|
| 1 | `resolving-vlan` | Segment-lifecycle queue | As for bare metal | Run fails before any VM exists |
| 2 | `validating-infraenv` | MCE queue | `redbull.io/size: kv<cpu>` makes it a VM run. Flavor, vCPUs and zone come from the InfraEnv's labels; the site and lifecycle come from the MCE's name | `InfraEnvAgentLabelsError`, `MceNameNotConventionalError`, or `NamedServerOnKubevirtInfraEnvError` for named servers, before any VM exists |
| 3 | `checking-kubevirt-bmc` | MCE queue | Confirm the worker's three `KUBEVIRT_BMC_*` settings: the kubevirt-redfish address pattern, naming `{kv_cluster}`, and one Redfish login for every KV cluster | `KubevirtBmcNotConfiguredError`, before any VM exists |
| 4 | `creating-vm` | `create-vm-for-<parent workflow id>` | The child takes the zone's lock (AD32), picks the oldest KV cluster that fits (AD33) and creates the VM Halted: `<cpu>` vCPUs, `<cpu> × 7.5` GiB, KubeMacPool's MAC, named `ocp-<flavor>-kv<cpu>-<site>-<serial>`, labelled `redbull.io/created-by` and `redbull.io/kv-cluster` ([21](21-create-vm.md)). The run checks the answer: a Kubernetes name, a MAC, the InfraEnv's namespace | No VM: `CreateVmFailedError`, with nothing written on the MCE. An unusable answer: VM deleted, run fails |
| 5 | `selecting-server` | MCE queue | Check that the VM's name is free on the MCE | VM deleted, run fails (`VmNameClashError`). The BareMetalHost already under that name is another machine's and stays |
| 6 | `creating-nmstateconfig`, `creating-secret`, `creating-baremetalhost` | MCE queue | In that order, so the VM never boots a discovery image older than its network config. The NMStateConfig gives one NIC, `enp1s0`, with the VLAN directly on it (`enp1s0.<vlan>` on DHCP) and no bond. The BareMetalHost points at the VM's Redfish endpoint on its KV cluster's kubevirt-redfish. All three carry `redbull.io/installed-by`; the BareMetalHost also carries `redbull.io/kv-cluster` and `redbull.io/created-by`, so `remove-server-from-mce` can find and delete the VM ([22](22-delete-vm.md)) | Host out of the MCE, VM deleted, run fails (§5) |
| 7 | `awaiting-agent` | MCE queue | Ironic boots the discovery ISO by virtual media through kubevirt-redfish; wait up to an hour for the Agent. The Agent completes the run | §5 |

---

## 5 :: Failure handling

### A bare-metal run that ends without an Agent

1. Remove the NMStateConfig and the BareMetalHost.
2. IPMI: delete the server's MACs from the site's PXE VM, while the lock is still the run's.
3. Put the server in `MAINTENANCE` in server-scan, so it stays out of every draw until a person
   clears it.
4. Release the lock, and fail with `AgentNeverAppearedError`, naming where the host's own state
   points.

### A VM run that ends without an Agent

1. Take the host out of the MCE: delete the NMStateConfig, the BareMetalHost and its Secret, and
   wait for metal3 to release the host. metal3 powers the VM off through the VM's own
   kubevirt-redfish.
2. Delete the VM on its KV cluster by its run-id label (`deleting-vm`), on the cluster's own queue,
   retried until the cluster answers.
3. Fail, saying what was removed from the MCE and what happened to the VM.

A host still deleting at the deadline keeps its VM, and the failure names the VM to delete once the
host is gone. A resource under the VM's name on the MCE that belongs to another host
(`BmhConflictError`) is left as it is, and the VM is deleted.

### Cancellation

A cancelled run that has written to the MCE takes the machine out through a
`remove-server-from-mce-<server>` child, which also deletes a VM right after metal3 releases its
host (AD36). Bare metal then has its lock released. A cancel that came before the VM's
BareMetalHost existed leaves the removal no labels to follow, so the run deletes the VM itself.

A cancel before the VM exists stops the `create-vm` child, which removes its own VM, and so does a
parent terminated while the child runs. An installed machine stays.

### Classification

| Condition | Treatment |
|---|---|
| VLAN or InfraEnv missing, InfraEnv labels incomplete | Run fails before any server is drawn |
| No server available | Run fails. The controller's next pass orders again; after repeated hardware failures it probes every 20 minutes |
| Server unusable at selection | Lock returned, run fails with the reason. A new run draws another server |
| VM run: InfraEnv labels, the MCE's name or the KubeVirt BMC settings unusable; named servers on a VM InfraEnv | Run fails before any VM exists |
| VM run: `create-vm` makes no VM, for example no KV cluster in the zone has room | Run fails, with nothing written on the MCE ([21](21-create-vm.md)) |
| VM run: the VM's name already on the MCE | VM deleted, run fails; the other host stays |
| No Agent within the hour | Bare metal: rolled back, server to `MAINTENANCE`, run fails. VM: host out of the MCE, VM deleted, run fails |
| Anything else | Retried with capped backoff |

---

## 6 :: Idempotency

- One running workflow per id: each slot, and each named server, runs once at a time.
- Every create is create-if-absent; an existing resource is success.
- server-scan's lock is held in the run's id, so a retry continues with the same server.
- Publishing a boot entry older than the one already there is success.
- An NMStateConfig is named after its server, like its BareMetalHost. One installed under the
  earlier name, `nmstate-config-<server>`, is read and deleted under either name.

---

## 7 :: Outputs

| Field | Notes |
|---|---|
| Per-slot report | `started`, `already_running` or `failed`, with the workflow id |
| Per-run result | The Agent produced, or the reason the run failed |

---

## 8 :: Built today vs. the architecture

`team-redbull/workflows`, `main`, as of 2026-12-01:

| # | Architecture | Built today |
|---|---|---|
| 1 | A VM pool's run builds its VM through a `create-vm` child, then installs that VM (AD29) | Built (merged 2026-11-30) |
| 2 | The draw matches the zone, which server-scan holds from the ACI leaf (naming convention §2) | The draw matches flavor, size and site (`_POOL_LABELS`) |
| 3 | Every run labels its objects `redbull.io/installed-by: <run id>` (AD37) | Built |
| 4 | `create-vm` places a VM on the oldest KV cluster that fits, under the zone's lock (AD32, AD33) | Built: `kv_zone_lock.py` hands the zone to one run at a time, and `create-vm` stops at the oldest cluster that fits |
| 5 | VM names `ocp-<flavor>-kv<cpu>-<site>-<serial>` (naming convention §1) | Built: `create-vm` names VMs this way, with an 8-character serial that is also the VM's SMBIOS serial, and reads the convention's InfraEnv names |
| 6 | A VM's BareMetalHost carries `redbull.io/kv-cluster` and `redbull.io/created-by` (naming convention §3.1) | Built |
| 7 | A cancelled VM run's removal deletes the VM (AD36) | On `main`, `remove-server-from-mce` leaves the VM and the run deletes it itself, giving up after 10 minutes. [team-redbull/workflows#29](https://github.com/team-redbull/workflows/pull/29), open, moves the delete into the removal |

---

## 9 :: Open questions

1. **One Redfish login for every KV cluster.** `KUBEVIRT_BMC_USERNAME` and `_PASSWORD` serve every
   KV cluster's kubevirt-redfish, held on every MCE's worker: a login per KV cluster, or a decision
   to accept one.
2. **Still to prove in the lab:** an MCE and a KV cluster that are separate clusters, so the MCE's
   Ironic reaches each KV cluster's kubevirt-redfish, and the production network attachment.

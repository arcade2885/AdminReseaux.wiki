Tp 2 – Clustering et SAN  
**Group ID:** 13  
**Date:** November 7, 2026  


## 1. Infrastructure & Network Topology

### Hypervisor Details
* **Hypervisor 1 (Primary):** `hyp13` (`10.250.0.13`)
* **Hypervisor 2 (Secondary):** `hyp113` (`10.250.0.113`)

### Interface Mapping & Network Bridges
To separate traffic domains and optimize performance, specific Linux Bridges were configured across physical network interfaces (`nic0` through `nic3`). Jumbo frames ($\text{MTU} = 9000$) were configured on the SAN network to optimize block storage transmission.

| Bridge Name | Function | IP Address (`hyp13`) | IP Address (`hyp113`) | Physical Port | Configuration Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`vmbr0`** | Hypervisor Management | `172.31.80.13/24` | `172.31.80.113/24` | `nic0` | Default Management Interface |
| **`VmNET`** | VM Traffic Network | None (Unassigned) | None (Unassigned) | `nic1` | VLAN Aware enabled |
| **`migration`**| Cluster & Live Migration | `10.250.1.13/24` | `10.250.1.113/24` | `nic2` | Isolated inter-node communication |
| **`san`** | iSCSI SAN Storage | `10.250.0.13/24` | `10.250.0.113/24` | `nic3` | **MTU: 9000** (Jumbo Frames) |

---

## 2. Implementation Steps

### 2.1 Network Configuration
Each bridge was created via the Proxmox Web GUI under **Node > Network**:
1. **SAN Bridge (`san`):** Associated with `nic3`, assigned IP `10.250.0.13/24` (on `hyp13`) and `10.250.0.113/24` (on `hyp113`), with MTU explicitly set to `9000`.
2. **Migration Bridge (`migration`):** Associated with `nic2`, assigned IP `10.250.1.13/24` (on `hyp13`) and `10.250.1.113/24` (on `hyp113`).
3. **VM Network Bridge (`VmNET`):** Associated with `nic1`, configured as VLAN-aware without an IP address.

---

### 2.2 Cluster Creation
1. Initiated cluster creation on `hyp13`:
   * **Cluster Name:** `cluster-13`
   * **Cluster Network (Corosync Link 0):** Bound to `10.250.1.13` (`migration` bridge).
2. Extracted **Join Information** from `hyp13` and executed the join command from `hyp113`.
3. Navigated to **Datacenter > Options > Migration Settings** and set the dedicated network to `10.250.1.0/24` to ensure migration traffic does not saturate management or production VM networks.

---

### 2.3 iSCSI & Shared LVM Storage Setup
1. **iSCSI Target Setup:**
   * **Path:** `Datacenter > Storage > Add > iSCSI`
   * **ID:** `stu13`
   * **Portal:** `10.250.0.203`
   * **Target:** `iqn.2024-10.local:group13`
   * **Nodes:** All (No restrictions)
   * **Option:** *Use LUNs directly* selected.

2. **LVM Volume Group Creation:**
   * **Path:** `Datacenter > Storage > Add > LVM`
   * **ID:** `stu13`
   * **Base Storage:** `stu13 (iSCSI)`
   * **Base Volume:** `CH 00 ID 0 LUN 0`
   * **Volume Group:** `13`
   * **Shared:** Enabled ($\checkmark$)

---

## 3. Verification, Testing & Troubleshooting

### 3.1 Troubleshooting Migration Failures

During the initial VM migration validation, two configuration issues were identified and resolved:

#### Issue A: Local CD/DVD Drive Attachment
* **Symptom:** Migration wizard raised an error: `Cannot migrate VM with local CD/DVD`.
* **Root Cause:** The virtual machine had an ISO image mounted to its virtual CD/DVD drive residing on local storage.
* **Resolution:** Unmounted/removed the virtual ISO image prior to initiating migration.

#### Issue B: Network Bridge Name Mismatch
* **Symptom:** Migration task aborted with error: `[hyp113] bridge 'VmNet' does not exist`.
* **Root Cause:** Case-sensitivity discrepancy between bridge definitions on the two hypervisors (e.g., `VmNET` vs `vmNet`).
* **Resolution:** Standardized bridge naming across both `hyp13` and `hyp113` network configurations to ensure identical interface labels (`VmNET`).

---

### 3.2 Successful Live VM Migration
After standardizing network interface names, live migration of `VM 101` from `hyp13` to `hyp113` was executed successfully:

* **Migration Type:** Online / Live Migration
* **Transport Network:** Dedicated Migration Network (`10.250.1.113`)
* **Storage Transfer Rate:** Peak throughput reached $\approx 2.0\text{ GiB/s}$ across the network mirror job.
* **Downtime:** $82\text{ ms}$ total cutover downtime.
* **Result:** Task completed successfully without dropping VM state or active network sessions.

---

### 3.3 Network Connectivity Verification
To confirm continuous reachability post-migration, ICMP echo requests (pings) were generated from the virtual guest machine (`arcade@arcade`) to another host on the subnetwork (`10.13.0.52`).

```text
arcade@arcade:~$ ping 10.13.0.52
PING 10.13.0.52 (10.13.0.52) 56(84) bytes of data.
64 bytes from 10.13.0.52: icmp_seq=1 ttl=64 time=1.07 ms
64 bytes from 10.13.0.52: icmp_seq=2 ttl=64 time=0.700 ms
64 bytes from 10.13.0.52: icmp_seq=3 ttl=64 time=0.697 ms
64 bytes from 10.13.0.52: icmp_seq=4 ttl=64 time=1.23 ms
64 bytes from 10.13.0.52: icmp_seq=5 ttl=64 time=0.635 ms
64 bytes from 10.13.0.52: icmp_seq=6 ttl=64 time=0.736 ms
^C
--- 10.13.0.52 ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5037ms
rtt min/avg/max/mdev = 0.635/0.844/1.230/0.222 ms
```

**Verification Outcome:** $0\%$ packet loss confirmed uninterrupted network functionality following host relocation.

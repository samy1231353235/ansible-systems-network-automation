# Proxmox VE — High Availability Cluster

Academic team project · Fall 2026 · Collège de Maisonneuve

## Objective
Build a three-node Proxmox cluster in VMware Workstation, use shared storage, automate application services and demonstrate VM recovery after a host failure. This is a jointly completed project; individual contributions have not been independently separated.

## Architecture
```mermaid
flowchart TD
 M[Management network] --- P1[PVE1]
 M --- P2[PVE2]
 M --- P3[PVE3]
 P1 --- S[Separate storage network]
 P2 --- S
 P3 --- S
 S --- N[storage1 / NFS / ZFS-backed NFS]
 P1 -. preferred .-> W[VM101 Apache]
 P2 -. preferred .-> D[VM102 MariaDB]
 P3 --- A[VM103 Ansible controller]
 A --> W
 A --> D
```
Proxmox VE 9.2.x; three Ubuntu 24.04 VMs; shared NFS and a second NFS export backed by a ZFS dataset with LZ4 compression. Each node has management and storage bridges. VM101 and VM102 are HA-managed with node-affinity rules.

| Resource | Preferred node | Alternative nodes |
|---|---|---|
| VM101 / Apache | pve1 | pve2, pve3 |
| VM102 / MariaDB | pve2 | pve1, pve3 |

## Reported validation — November 18, 2026
- Four inter-node network tests: no packet loss.
- Shared NFS storage visible on the three nodes; each VM had a 10 GB shared disk.
- Apache and MariaDB active and enabled.
- Two Ansible runs: ok=3, failed=0, unreachable=0, changed=0 (already configured).
- With pve1 powered off: quorum preserved and VM101 restarted on pve2. Apache returned HTTP 200 after restart; MariaDB remained active.
- After pve1 returned: VM101 returned to pve1; VM102 remained on pve2.

The test involved a brief interruption. Exact downtime was not measured. Shared NFS remained a single storage-server dependency; this was not a fully redundant production architecture. No initial installation screenshot was retained.

## Documentation status
This public case study summarizes the completed team report. Original configurations and reconstructed examples are not published here. A separate repository is planned.

Source: completed team report, dated November 18, 2026, sections 2–11. Original screenshots and course documents retained privately; this is a paraphrased summary. Documentation and examples AI-assisted.
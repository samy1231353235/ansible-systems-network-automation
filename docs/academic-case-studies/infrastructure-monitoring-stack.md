# Infrastructure Monitoring — Prometheus, Grafana and Nagios

Academic labs · Fall 2026

## Prometheus / Grafana
A central monitoring system collected Linux metrics via Node Exporter, Windows metrics via Windows Exporter, and network interface metrics through SNMP Exporter. Grafana used Prometheus as its data source, with Alertmanager handling alerts.

```mermaid
flowchart LR
 L[Linux / Node Exporter] --> P[Prometheus]
 W[Windows Exporter] --> P
 S[SNMP Exporter] --> P
 N[SNMP agent] --> S
 P --> G[Grafana]
 P --> A[Alertmanager]
```
The completed October 9 report describes six Grafana panels: target status, CPU, memory, disk utilization, inbound SNMP traffic and interface status. Observed Linux root utilization was approximately 10.09%; Windows memory utilization was 54.84% at one reading.

Three alert rules were validated with promtool. Stopping Node Exporter triggered the target-down alert (pending → firing → received by Alertmanager); the exporter was restarted and all four targets were UP again.

The original report uses SNMP community-based polling; the public example does not include that community. Prefer SNMPv3 authPriv in real deployments.

## Nagios
A separate completed worksheet covers an AlmaLinux Nagios server, Cisco CSR1000v and two Windows Server 2019 systems. It documents the router CPU OID index 7, processor-memory pool index 1 and measured memory values. It also describes NRPE DNS service/process checks and WMI uptime/DHCP/free-memory checks. Original Nagios configuration files and independent execution logs have not been retrieved, so those are documented as lab scope, not as independently verified results. Legacy insecure NRPE and disabled firewalls are not recommended for production.

## Documentation status
This public case study summarizes the completed reports. Original configurations and reconstructed examples are not published here. A separate repository is planned.

Sources: completed Prometheus/Grafana report dated October 9, 2026 and completed Nagios worksheet. No credentials, personal hostnames, raw screenshots, or original assignment are included. AI-assisted reconstruction; not re-executed.
# Lab Architecture

## 1. Overview

This section documents the infrastructure underlying the SOC Home Lab: the hypervisors in use, the virtual machine inventory, IP addressing, the Active Directory domain, and the network topology connecting the attacker and target systems to the centralized SIEM.

## 2. Hypervisors

The lab runs across two hypervisors on the same physical host:

| Hypervisor | Purpose |
|---|---|
| VMware (Workstation/Player) | Hosts the "enterprise" side of the lab: endpoint, domain controller, and SIEM |
| Oracle VirtualBox | Hosts the attacker machine (and an unused firewall VM, see Section 6) |

Running two hypervisors side by side initially caused a networking problem: each hypervisor creates its own isolated NAT network by default, so VMs on VMware's NAT and VMs on VirtualBox's NAT could not reach each other out of the box. This was resolved by assigning static IP addresses on a shared addressable range and verifying reachability with `ping` between machines (see Section 5).

## 3. Virtual Machine Inventory

| Hostname | Hypervisor | Operating System | Role | IP Address |
|---|---|---|---|---|
| `VM_WIN11` | VMware | Windows 11 | Domain-joined endpoint, Sysmon-instrumented, SMB assessment target | `192.168.x.x` |
| `DC01` | VMware | Windows Server 2019 | Active Directory Domain Controller, Sysmon-instrumented | `192.168.x.x` |
| *(elca)* | VMware | Ubuntu Server | Splunk Enterprise (SIEM / indexer) | `192.168.x.x` |
| *(Kali)* | VirtualBox | Kali Linux | Attacker / security testing machine | `10.0.x.x` |

## 4. Active Directory

- **Domain:** `firstserver.local`
- **Domain Controller:** `DC01` (Windows Server 2019)
- **Domain-joined members:** `VM_WIN11`

`VM_WIN11` was joined to the domain to support Kerberos-based authentication scenarios in later attack-simulation phases (lateral movement, Kerberoasting), rather than operating as a standalone workgroup endpoint.

## 5. Network Topology

All four active machines communicate over NAT networking, with the Kali VM (VirtualBox, default NAT range `10.0.x.0/24`) reaching the VMware-hosted machines (`192.168.x.0/24`) across the hypervisor boundary. Connectivity was explicitly verified with `ping` between Kali and both `VM_WIN11` and `DC01` after static IP assignment.

```
                    ┌─────────────────────────────┐
                    │   VMware (NAT 192.168.60.0/24)│
                    │                               │
                    │  VM_WIN11      DC01           │
                    │  .a          .b               │
                    │       \        /              │
                    │        \      /               │
                    │     elca (Splunk)             │
                    │          .c                   │
                    └──────────────┬────────────────┘
                                   │
                        (cross-hypervisor NAT,
                         static IP + verified ping)
                                   │
                    ┌──────────────┴────────────────┐
                    │  VirtualBox (NAT 10.0.x.0/24)   │
                    │                                 │

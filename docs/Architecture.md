# HomeLab Sequel — Architecture Overview

This document provides a high‑level overview of the HomeLab Sequel environment, including physical layout, network topology, virtualization stack, Windows infrastructure, and supporting services. It serves as the primary reference for understanding how all components interact.

---

## 1. Physical Layout

### Compute
- ESXi01 — Dell server (VMware ESXi)
- ESXi02 — Dell server (VMware ESXi)
- PAW (Privileged Access Workstation)
- Windows Server DC01 (virtual)
- Ubuntu automation server (virtual)

### Network
- Cisco 891F router (WAN + LAN gateway)
- TP‑Link 5‑port unmanaged switch (LAN distribution)
- ISP fiber termination port (WAN uplink)

### Storage
- Local ESXi datastores
- Optional NAS (future phase)

---

## 2. Network Topology

### WAN
- ISP → TP‑Link → Cisco 891F Gi8 (WAN)
- DHCP from ISP (multiple public IPs available)

### LAN
- Cisco 891F LAN interfaces → TP‑Link → ESXi hosts, PAW, servers

### VLANs (planned)
- VLAN 10 — Management
- VLAN 20 — Servers
- VLAN 30 — Clients
- VLAN 40 — DMZ (optional)
- VLAN 99 — Native

### IP Plan (to be expanded)
- 10.0.10.0/24 — Management
- 10.0.20.0/24 — Servers
- 10.0.30.0/24 — Clients

---

## 3. Virtualization Stack

### ESXi Hosts
- ESXi01 — primary compute
- ESXi02 — secondary compute
- Shared vSwitch design
- VMkernel ports for:
  - Management
  - vMotion
  - Storage (future)

### vCenter Server Appliance
- Deployed on ESXi01
- Manages both hosts
- Provides:
  - Clustering
  - Templates
  - Centralized management

---

## 4. Windows Infrastructure

### Domain Controller (DC01)
- Active Directory Domain Services
- DNS
- DHCP (LAN)
- GPO baseline

### OU Structure (planned)
- /Users
- /Computers
- /Servers
- /Service Accounts
- /Admin

---

## 5. Automation & Tools

### PowerShell
- AD management
- DHCP automation
- VM provisioning (future)

### Bash / Python
- Linux service automation
- Monitoring scripts
- Backup utilities

---

## 6. Security & Hardening

### Network
- Cisco ACLs
- NAT/PAT rules
- Segmented VLANs

### Windows
- GPO baseline
- Secure admin workstation (PAW)

### VMware
- Role-based access
- Secure vCenter configuration

---

## 7. Roadmap Integration

This architecture document aligns with the project roadmap:

- Phase 1 — Foundation (current)
- Phase 2 — VMware build
- Phase 3 — Windows infra
- Phase 4 — Networking & security
- Phase 5 — Automation
- Phase 6 — Documentation & interview prep

---

## 8. Notes

This document evolves as the homelab grows.  
All changes are tracked in `CHANGELOG.md` and `PROGRESS_LOG.md`.


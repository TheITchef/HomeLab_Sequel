# Network Topology — HomeLab Sequel

This document describes the physical and logical network topology of the HomeLab Sequel environment.  
It serves as the reference for routing, switching, VMware networking, and Windows infrastructure.

---

## 1. Physical Topology Overview


```mermaid
flowchart TD
    ISP["**ISP Fiber**\nTermination port"]
    R891["**Cisco 891F**\nWAN edge — Gi8 WAN / Gi0–7 LAN"]
    C3850["**Cisco 3850**\nCore L3 — VLANs / inter-VLAN routing"]

    ISP -->|"WAN DHCP"| R891
    R891 -->|"LAN trunk / VLANs"| C3850

    C3850 --> ESXi01
    C3850 --> MS01
    C3850 --> PAW

    ESXi01["**ESXi01**\nDell R620 H710\nMgmt/vMotion — VLAN 10/20"]
    MS01["**MS01**\nHPE DL360 Gen9\nAD/DNS/DHCP — VLAN 20"]
    PAW["**PAW**\nAdmin workstation\nVLAN 30"]

    ESXi01 --> R620H310
    MS01 --> Ubuntu
    PAW --> WiFi

    R620H310["**Dell R620 H310**\nAvailable host — future role TBD"]
    Ubuntu["**Ubuntu automation**\nScripts / tools — VLAN 20"]
    WiFi["**Wi-Fi AP (AX12)**\nVLAN 30"]

    C3850 -->|"OOB / mgmt"| MGMT3560
    MGMT3560["**Cisco 3560CG MGMT**\nDedicated mgmt switch — VLAN 10 only"]
    MGMT3560 -->|"OOB / mgmt"| OOB
    OOB["**OOB switch (D-Link)**\niDRAC / iLO / mgmt only"]
```









---

## 2. Components

### WAN
- ISP Fiber Termination Port  
- Public IP via DHCP  
- No VLAN tagging required (based on PAW + home router behavior)

### Core Router
- **Cisco 891F**
  - Gi8 = WAN
  - Gi0–Gi7 = LAN
  - NAT/PAT
  - DHCP relay (future)
  - VLAN segmentation (planned)

### Distribution Switch
- **TP-Link 5-Port Unmanaged**
  - Acts as simple L2 fan-out
  - No VLAN capability
  - Connects ISP → Cisco → ESXi → PAW

### Compute
- **ESXi01**
- **ESXi02**
- VMkernel:
  - Management
  - vMotion
  - (future) Storage

### Windows Infrastructure
- **DC01**
  - AD DS
  - DNS
  - DHCP (LAN)
  - GPO baseline

### Admin Workstation
- **PAW**
  - Used for Cisco, ESXi, vCenter, AD administration

---

## 3. Logical Topology

### VLANs (planned)
- VLAN 10 — Management  
- VLAN 20 — Servers  
- VLAN 30 — Clients  
- VLAN 40 — DMZ  
- VLAN 99 — Native  

### IP Plan (planned)
- 10.0.10.0/24 — Management  
- 10.0.20.0/24 — Servers  
- 10.0.30.0/24 — Clients  

---

## 4. Routing & Firewall

- Cisco 891F handles:
  - WAN DHCP
  - NAT/PAT
  - Static routes (future)
  - ACLs (future)
  - Inter-VLAN routing (future)

---

## 5. Notes

This topology will evolve as the homelab expands.  
Changes are tracked in `CHANGELOG.md` and `PROGRESS_LOG.md`.



# 3. Detailed Server & Device Inventory

This section provides hardware-level and role-level details for all physical and virtual systems in the HomeLab Sequel environment.

---

## 3.1 Physical Servers

### ESXi01 — Primary Compute Host
- **Model:** Dell PowerEdge R620  
- **CPU:** Dual Intel Xeon E5 series  
- **Cores:** 16 total  
- **RAM:** 128 GB  
- **Storage:** 480 GB SSD (local datastore)  
- **Network:** Dual 1GbE NICs  
- **Role:** Primary VMware ESXi host  
- **VMkernel Ports:**  
  - Management  
  - vMotion  
- **Planned:**  
  - iSCSI/NFS storage  
  - vSAN-ready configuration  
- **Notes:** Runs vCenter Server Appliance (VCSA)

---

### ESXi02 — Secondary Compute Host
- **Model:** Dell PowerEdge R620  
- **CPU:** Dual Intel Xeon E5 series  
- **Cores:** 16 total  
- **RAM:** 128 GB  
- **Storage:** 480 GB SSD  
- **Network:** Dual 1GbE NICs  
- **Role:** Secondary ESXi host for HA/DRS  
- **VMkernel Ports:**  
  - Management  
  - vMotion  
- **Planned:**  
  - Cluster integration  
  - Shared storage connectivity

---

## 3.2 Network Infrastructure

### Cisco 891F — Core Router & Gateway
- **WAN Interface:** Gi8  
- **LAN Interfaces:** Gi0–Gi7  
- **Routing:** Static + Inter-VLAN (planned)  
- **Firewall:** ACLs (planned)  
- **NAT/PAT:** Enabled  
- **WAN Type:** DHCP from ISP  
- **Notes:**  
  - Currently troubleshooting WAN DHCP  
  - Supports VLAN segmentation for future phases  
- **Config stored in:**  
  - **[network/cisco](ca://s?q=Add_Cisco_configs)**

---

### TP-Link 5-Port Unmanaged Switch
- **Ports:** 5 × 1GbE  
- **Role:** LAN distribution  
- **VLAN Support:** None  
- **Notes:**  
  - Acts as simple fan-out  
  - Connects ISP → Cisco → ESXi → PAW

---

## 3.3 Windows Infrastructure

### DC01 — Domain Controller (Virtual Machine)
- **OS:** Windows Server 2025 Standard  
- **CPU:** 4 vCPUs  
- **RAM:** 8 GB  
- **Storage:** 80 GB VMDK  
- **Roles:**  
  - Active Directory Domain Services  
  - DNS  
  - DHCP  
- **IP:** 10.0.20.10 (planned)  
- **Hostname:** itc-uvy-dc01  
- **Notes:**  
  - Authoritative DNS for homelab  
  - DHCP scopes will be defined in **[windows/dhcp](ca://s?q=Generate_AD_structure)**

---

## 3.4 Linux Infrastructure

### Ubuntu Automation Server (VM)
- **OS:** Ubuntu Server 22.04 LTS  
- **CPU:** 2 vCPUs  
- **RAM:** 4 GB  
- **Storage:** 40 GB  
- **Role:**  
  - Automation  
  - Scripts  
  - Monitoring  
- **Tools:**  
  - PowerShell Core  
  - Python  
  - Bash  
- **Notes:**  
  - Will host backup scripts and monitoring tools  
  - Documentation in **[automation](ca://s?q=Create_automation_folder)**

---

## 3.5 Administrative Workstation

### PAW — Privileged Access Workstation
- **OS:** Windows 11  
- **Role:**  
  - Cisco administration  
  - ESXi/vCenter management  
  - AD/DNS/DHCP management  
- **Notes:**  
  - Used for secure administration  
  - Connected directly to TP-Link switch

---

## 3.6 Future Additions (Planned)
- NAS for shared storage  
- vSAN-ready configuration  
- Firewall appliance (OPNsense or pfSense)  
- Monitoring stack (Zabbix, Prometheus, Grafana)  
- Backup server (Veeam or Nakivo)  

## 3.7 HPE MS01 — ESXi Host

- **Model:** HPE ProLiant MicroServer  
- **CPU:** Intel Xeon-class  
- **Cores:** 4–8 (depending on config)  
- **RAM:** 32–64 GB  
- **Storage:** SSD datastore  
- **Network:** 1GbE NICs  
- **Role:** Secondary ESXi compute node  
- **VMkernel Ports:**  
  - Management (VLAN 10)  
  - vMotion (VLAN 10/20)  
- **Notes:**  
  - Connected to Cisco 3850  
  - Used for test VMs, Windows infra, and automation workloads  
  - Documented under **[vmware](ca://s?q=Generate_vmware_configs)**

---

## 3.8 Cisco 3560CG — Management Switch

- **Model:** Cisco Catalyst 3560CG  
- **Ports:** 8 × 1GbE  
- **Role:** Dedicated management switch  
- **VLAN:**  
  - VLAN 10 — MGMT  
- **Purpose:**  
  - Isolate management traffic  
  - Provide clean path for ESXi mgmt, iDRAC/iLO, PAW mgmt  
- **Notes:**  
  - Connected upstream to Cisco 3850  
  - No IP routing (L2 only)  
  - Used for secure OOB-style access  
  - Documented under **[network/cisco](ca://s?q=Add_Cisco_configs)**


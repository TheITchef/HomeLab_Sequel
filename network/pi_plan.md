# HomeLab Sequel — IP Plan

This IP plan defines all addressing for the homelab environment, including management, server, client, and future DMZ segments. It aligns with the Cisco 891F → Cisco 3850 → Cisco 3560CG topology.

---

## 1. VLAN Overview

| VLAN | Name        | Purpose                        | Subnet            |
|------|-------------|--------------------------------|-------------------|
| 10   | MGMT        | ESXi mgmt, iDRAC/iLO, PAW mgmt | 10.0.10.0/24      |
| 20   | SERVERS     | MS01, Ubuntu, future servers   | 10.0.20.0/24      |
| 30   | CLIENTS     | PAW, Wi-Fi Admin               | 10.0.30.0/24      |
| 40   | DMZ (future)| Reverse proxy, lab services    | 10.0.40.0/24      |
| 99   | Native      | Switch uplinks                 | 10.0.99.0/24      |

---

## 2. Core Devices

| Device              | Role               | VLAN | IP Address       |
|---------------------|--------------------|------|------------------|
| Cisco 891F          | WAN Edge Router    | 99   | 10.0.99.1        |
| Cisco 3850          | Core L3 Switch     | 99   | 10.0.99.2        |
| Cisco 3560CG        | MGMT Switch (L2)   | 10   | N/A (L2 only)    |

---

## 3. Servers

| Device              | Role               | VLAN | IP Address       |
|---------------------|--------------------|------|------------------|
| ESXi01 (Dell H710)  | Hypervisor         | 10   | 10.0.10.11       |
| MS01 (HPE DL360)    | AD/DNS/DHCP        | 20   | 10.0.20.10       |
| Ubuntu Automation   | Scripts/Tools      | 20   | 10.0.20.20       |
| Dell R620 H310      | Future role        | 20/40| TBD              |

---

## 4. Clients

| Device              | Role               | VLAN | IP Address       |
|---------------------|--------------------|------|------------------|
| PAW                 | Admin Workstation  | 30   | 10.0.30.10       |
| Wi-Fi AP (Admin)    | Wireless Admin     | 30   | 10.0.30.20       |

---

## 5. DHCP Scopes (MS01)

| VLAN | Scope Range         | Gateway     | DNS Server     |
|------|----------------------|-------------|----------------|
| 20   | 10.0.20.50–10.0.20.200 | 10.0.20.1 | 10.0.20.10     |
| 30   | 10.0.30.50–10.0.30.200 | 10.0.30.1 | 10.0.20.10     |

---

## 6. Notes

- VLAN10 is **static only** (no DHCP).  
- VLAN20 and VLAN30 are DHCP-enabled via MS01.  
- VLAN40 reserved for future DMZ services.  
- VLAN99 used for uplinks and native VLAN.


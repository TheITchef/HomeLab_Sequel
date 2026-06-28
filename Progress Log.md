# Progress Log

A chronological log of work sessions, decisions, troubleshooting, and homelab development.

---

## 2026-06-28 — Evening Session
### Work Completed
- Removed old HomeLab_The_Sequel folder
- Created new HomeLab_Sequel directory
- Built clean repo structure for GitHub sync
- Added README.md with initial project description
- Reverted Cisco Gi8 MAC to original hardware address
- Investigated DHCP issue on Cisco WAN interface

### Observations
- Cisco Gi8 receives L2 broadcasts but no DHCP offers
- PAW and home router receive DHCP normally
- Issue likely physical topology or ISP uplink behavior

### Next Steps
- Verify correct ISP uplink port
- Document network topology in `/network`
- Add Cisco 891F configuration files
- Begin VMware folder population

---

## 2026-06-29 — Afternoon Session
### Work Completed
- Created CHANGELOG, PROGRESS_LOG, ROADMAP files
- Finalized repo structure for long-term tracking
- Prepared next steps for VMware and Windows documentation

### Next Steps
- Add ESXi01/ESXi02 configuration files
- Add vCenter deployment notes
- Add AD DS baseline documentation

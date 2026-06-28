# Cisco 3850 — Core L3 Switch Configuration
# HomeLab Sequel

This configuration defines VLANs, SVIs, trunks, access ports, and inter‑VLAN routing for the Cisco 3850 core switch.

---

## 1. VLAN Definitions

vlan 10
 name MGMT

vlan 20
 name SERVERS

vlan 30
 name CLIENTS

vlan 40
 name DMZ

vlan 99
 name NATIVE

---

## 2. SVI Interfaces (Layer 3 Gateways)

interface Vlan10
 description MGMT Gateway
 ip address 10.0.10.1 255.255.255.0
 no shutdown

interface Vlan20
 description SERVERS Gateway
 ip address 10.0.20.1 255.255.255.0
 no shutdown

interface Vlan30
 description CLIENTS Gateway
 ip address 10.0.30.1 255.255.255.0
 no shutdown

interface Vlan40
 description DMZ Gateway
 ip address 10.0.40.1 255.255.255.0
 no shutdown

interface Vlan99
 description Native VLAN / Uplinks
 ip address 10.0.99.2 255.255.255.0
 no shutdown

---

## 3. Enable Inter‑VLAN Routing

ip routing

---

## 4. Uplink to Cisco 891F (Router)

interface GigabitEthernet1/0/48
 description Uplink_to_Cisco_891F
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,40,99
 spanning-tree portfast trunk

---

## 5. Uplink to Cisco 3560CG (MGMT Switch)

interface GigabitEthernet1/0/47
 description Uplink_to_3560CG_MGMT
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,99
 spanning-tree portfast trunk

---

## 6. ESXi01 (Dell R620 H710)

interface GigabitEthernet1/0/1
 description ESXi01_Trunk
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 spanning-tree portfast trunk

---

## 7. MS01 (HPE DL360 Gen9 — Windows Infra)

interface GigabitEthernet1/0/2
 description MS01_Servers
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast

---

## 8. Ubuntu Automation Server

interface GigabitEthernet1/0/3
 description Ubuntu_Automation
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast

---

## 9. Dell R620 H310 (Future Role)

interface GigabitEthernet1/0/4
 description Dell_R620_H310_Future
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast

---

## 10. PAW (Admin Workstation)

interface GigabitEthernet1/0/10
 description PAW_Admin
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast

---

## 11. Wi-Fi AP (Admin)

interface GigabitEthernet1/0/11
 description WiFi_AP_Admin
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast

---

## 12. Management & Housekeeping

service timestamps debug datetime msec
service timestamps log datetime msec
no ip domain-lookup

---

## 13. Save Configuration

write memory


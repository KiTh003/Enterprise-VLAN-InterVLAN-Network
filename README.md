# Enterprise VLAN & Inter-VLAN Routing

## Overview

This project demonstrates the design and implementation of a small enterprise network using Cisco Packet Tracer.

Three departments (HR, Finance, and IT) are separated into different VLANs while maintaining secure communication through Inter-VLAN Routing using the Router-on-a-Stick method.

---

## Network Topology

- 1 Router
- 1 Layer 2 Switch
- 6 PCs
- 3 VLANs

---

## VLAN Configuration

| VLAN | Department | Network |
|------|------------|----------------|
|10|HR|192.168.10.0/24|
|20|Finance|192.168.20.0/24|
|30|IT|192.168.30.0/24|

---

## Features

- VLAN Segmentation
- Router-on-a-Stick
- IEEE 802.1Q Trunking
- DHCP Configuration
- Dynamic IP Address Assignment
- Inter-VLAN Communication
- Network Verification & Troubleshooting

---

## Verification

✔ show vlan brief

✔ show interfaces trunk

✔ show ip interface brief

✔ show ip route

✔ Successful ping between all VLANs

---

## Skills Demonstrated

- VLAN Configuration
- Cisco Switching
- Router Configuration
- DHCP
- Network Troubleshooting
- Inter-VLAN Routing
- IP Addressing
- Subnetting

---

## Tools Used

- Cisco Packet Tracer

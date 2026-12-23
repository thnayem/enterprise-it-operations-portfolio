# Cocola Office IT Infrastructure Setup & Readiness

## Project Overview

**Environment:** Cocola office environment  
**User scale:** 40+ employees  
**Project scope:** End-to-end office IT infrastructure readiness, from design and physical deployment through testing, disaster-recovery (DR) drill activities and documentation.

I handled the planning and implementation of the office IT setup, coordinating the network, wireless, CCTV, telephony, attendance integration and end-user workstation requirements so the office could become operational.

## Scope Delivered

### 1. Network Infrastructure and Server Rack

- Prepared and organized the office server rack and associated network equipment.
- Connected the office MikroTik router/network to the Head Office (HO) core switching environment through the MikroTik-based network path.
- Connected the office access switches downstream of the network aggregation layer.
- Established wired connectivity for office work areas and shared services.
- Prepared and documented the physical and logical connectivity for operational support.

**High-level topology**

`HO Core Switch` → `MikroTik Network/Gateway` → `Office Uplink` → `Office Access Switches` → `Workstations / Printers / IP Phones / APs / CCTV / Attendance`

This is a conceptual representation of the described connectivity, not a publication of the production topology, addressing or configuration.

### 2. Wireless Network

- Installed and configured **5 × Ubiquiti UniFi U6 Pro** access points.
- Deployed wireless coverage for the office work areas.
- Integrated the APs with the office network and validated client connectivity.

### 3. CCTV and NVR

- Installed and connected **15 IP cameras** covering **6 office rooms/areas**.
- Integrated the cameras with the NVR for centralized recording and monitoring.
- Tested camera connectivity and recording visibility.

### 4. IP Telephony

- Deployed **20 IP phones** for office users.
- Configured internal PBX extension-based calling.
- Enabled outbound external calling on **2 designated phones**; the remaining phones were configured for internal calling according to the office requirement.
- Tested extension registration and internal call functionality, along with the permitted outbound calling paths.

### 5. Attendance System Integration

- Installed and network-connected the office **ZKTeco attendance device**.
- Integrated it with the **Head Office ZKBioTime server** for centralized attendance data handling.
- Validated device-to-server communication and attendance synchronization.

### 6. Shared Office Peripherals

- Set up shared network printer and scanner access for office users.
- Connected and tested shared peripheral access over the office network.

### 7. Desk-by-Desk User Readiness

- Prepared employee workstations for **40+ employees**.
- Set up desktop PCs and monitors at individual desks.
- Completed desk-side cabling, network connectivity and peripheral checks.
- Verified that each prepared workstation could access the required office network services.

## Delivery Lifecycle and Validation

I was responsible for the end-to-end delivery activities:

1. **Design and planning:** Reviewed office requirements, user count, room layout, connectivity and service dependencies.
2. **Physical deployment:** Prepared the rack, network devices, access switching, wireless APs, CCTV, phones, attendance device and desk-side equipment.
3. **Configuration and integration:** Connected the office network to the HO environment and integrated shared services.
4. **Testing and commissioning:** Checked wired and wireless access, camera/NVR connectivity, IP phone registration and calling permissions, attendance-server communication, printer/scanner access and workstation readiness.
5. **DR drill:** Carried out the project-related disaster-recovery drill activity and documented the exercise. Detailed scenarios, recovery timings and results are not published here.
6. **Documentation and handover readiness:** Recorded the setup and operational information needed for ongoing support.

## Project Scale at a Glance

| Component | Delivered scope |
|---|---:|
| Office users | 40+ employees |
| UniFi wireless access points | 5 × U6 Pro |
| IP cameras | 15 across 6 rooms/areas |
| NVR | 1 integrated recording platform |
| IP phones | 20 |
| Phones permitted for outbound external calls | 2 |
| Attendance integration | ZKTeco device to HO ZKBioTime server |
| Shared peripherals | Network printer and scanner |
| Workstation readiness | Desk-by-desk PC, monitor and cabling setup |

## Outcome

The office was prepared as an operational workplace with integrated wired and wireless connectivity, centralized CCTV recording, internal IP telephony with controlled outbound calling, centralized attendance connectivity, shared printing/scanning and desk-ready workstations for more than 40 employees.

The work covered the complete delivery cycle: **design, deployment, integration, testing, DR drill activities and documentation**.

## Public Documentation and Confidentiality

This case study is a sanitized description of work performed. It intentionally excludes internal IP addresses, VLAN IDs, device credentials, phone numbers, server addresses, detailed security settings, floor plans and confidential company information. The topology is conceptual and should not be treated as a configuration export.

---

Maintained by [Md. Tanvir Hossain](https://github.com/thnayem).

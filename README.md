# Enterprise IT Infrastructure & Operations Documentation

**IT Service Management | Infrastructure Operations | Asset & Configuration | Vendor & Procurement Workflows**

This repository is a technical documentation workspace for enterprise IT operations. It contains operational references, runbooks, reusable templates and sanitized examples covering service delivery across business functions and multi-site environments.

The material is a mix of practical references, study notes, independent examples and demonstration templates. It is not a copy of any employer's complete operating environment, and a template does not imply that a formal process was implemented by an employer.

![Enterprise IT operations overview](./docs/it-operations-overview.svg)

## Documentation areas

| Area | Topics |
|---|---|
| IP Telephony | Fanvil GRP2601, Grandstream UCM6301, extensions, SIP trunks, provisioning and call routing |
| CCTV & NVR | IP cameras, multi-site NVR/VMS, EPON/ONU camera access, recording, storage and retention |
| Fiber Connectivity | Optical links, EPON OLT/splitter/ONU architecture, ONU-to-PoE camera connectivity, SFPs and fiber troubleshooting |
| Monitoring | LibreNMS, Cacti, SNMP, device onboarding, graphs and alerts |
| Security Monitoring | Wazuh SIEM installation, Windows/Linux agent deployment, endpoint event monitoring and basic alert review |
| Email Services | Mail administration, mailbox setup, mail flow, DNS records and Outlook |
| End-user & Hardware | Printer/scanner/NAS, PC and laptop upgrades, Windows installation and diagnostics |
| ERP Support | User support, application triage, developer coordination and change handling |
| DBMS & SQL | Relational database fundamentals, read-only examples, backup/restore and performance basics |
| Attendance Systems | Face/fingerprint terminals, data flow, synchronization and troubleshooting |
| Data Centre & DR | Facility operations, backup strategy, RPO/RTO planning and recovery dependencies |
| Power & Cooling | UPS, generator, load, energy monitoring, cooling, airflow and rack planning |
| IT Service Management | Incident, Problem and Change references, service requests, escalation and service improvement |
| Asset & Configuration | Asset inventory, lifecycle tracking, configuration records and change references |
| Budget & Vendor Operations | Budget planning support, expenditure monitoring, supplier evaluation, SLA, warranty and procurement coordination |

## Browse the repository

- [IP Telephony](telephony/README.md)
- [Cocola Office IT Infrastructure Setup Case Study](case-studies/cocola-office-it-infrastructure-setup.md)
- [CCTV, NVR & Storage](cctv-nvr/README.md)
- [Fiber Connectivity, EPON & ONU Camera Access](fiber-connectivity/README.md)
- [LibreNMS & Cacti Monitoring](monitoring/README.md)
- [Wazuh SIEM: Installation & Endpoint Monitoring](security-monitoring/wazuh/README.md)
- [Mail Services](mail-services/README.md)
- [Endpoint, Printer, NAS & Hardware Support](endpoint-support/README.md)
- [ERP Application Support](erp-support/README.md)
- [DBMS & SQL References](database-sql/README.md)
- [Face & Fingerprint Attendance](attendance-systems/README.md)
- [Operations Runbooks](operations/README.md)
- [IT Management & Team Operations](management/README.md)
- [Leadership & Operations Playbook](management/leadership-and-operations-playbook.md)
- [IT Asset & Infrastructure Management Workbook Guide](management/templates/README.md)
- [Download: IT Infrastructure Management Public Demo Workbook](./IT_Infrastructure_Management_Public_Demo.xlsx)

## Infrastructure management workbook

The public demo workbook combines asset and component registers, issue/ticket tracking, service history, maintenance, stock, vendors, procurement and technical infrastructure documentation. Registers cover network devices, servers/VMs, CCTV/NVR, applications, IP/VLAN references, links, rack/port mapping, backup/recovery, configuration backup references, credential-vault references, validation, changes, licenses and sites.

**This is a demonstration template, not a live company record.** Use fictional or sanitized records in the public copy. Do not publish real device addresses, internal hostnames, network diagrams, credentials, backup files, customer or employee data, contracts or company configurations.

## Operational workflow references

The runbooks and examples emphasize service impact, affected users, confirmed facts, workaround availability, escalation and clear ownership. Change references cover scope, dependencies, approval, maintenance windows, rollback planning and post-change validation.

The management section includes references for incident handling, problem investigation, change coordination, service requests, task prioritization, team coordination, vendor/SLA follow-up, asset lifecycle, configuration documentation, budget planning support, procurement and operational reporting.

These are documentation and planning resources. They do not imply a specific management title, direct-report structure, budget authority or measured KPI unless supported by a separately documented example.

## Content classification and safe use

Pages may contain production-related experience described at a high level, sanitized references, lab/demo material or reusable templates. Check the classification and adapt each procedure to your organization's policies, products and service requirements.

Company records, customer information, credentials, private configurations and confidential contracts do not belong in this repository. Verify product model, software version and policy requirements before using a procedure.

## Related technical repositories

- [Network Engineering](https://github.com/thnayem/network-engineering-portfolio)
- [System & Server Administration](https://github.com/thnayem/system-server-virtualization-portfolio)
- [Web Projects & Deployment](https://github.com/thnayem/app-web-design-development-deployment-portfolio)

[Professional Portfolio Website](https://thnayem.github.io/) · [LinkedIn](https://www.linkedin.com/in/thnayem/)

---
Maintained by [Md. Tanvir Hossain](https://github.com/thnayem).


## Licensing

This repository uses separate licenses by content type:

- **MIT License** ([LICENSE](./LICENSE)): applies to original scripts, automation code, and software code authored by Md. Tanvir Hossain.
- **CC BY 4.0** ([LICENSE-CC-BY-4.0](./LICENSE-CC-BY-4.0)): applies to original technical documentation, runbooks, tutorials, written explanations, diagrams, and templates authored by Md. Tanvir Hossain. Reuse requires appropriate attribution and an indication of changes.

Copyright © 2026 Md. Tanvir Hossain. Third-party materials, vendor assets, trademarks, supplied packages, and content whose rights belong to others are excluded and remain subject to their respective terms. The licenses apply only to original material that I am authorized to license.

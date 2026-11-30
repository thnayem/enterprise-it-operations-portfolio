# IT Asset & Infrastructure Management Workbook

This public demo workbook is a reusable Excel template for organizing IT assets, support tickets, maintenance, stock, purchasing and technical infrastructure records. It is intended as a practical starting point for an IT team, not as a claim that a particular organization has adopted this exact process.

**Workbook:** [IT_Infrastructure_Management_Public_Demo.xlsx](../../IT_Infrastructure_Management_Public_Demo.xlsx)

## Workbook structure

The workbook is organized into 29 worksheets.

### Getting started and asset/service operations

| Worksheet | Purpose |
|---|---|
| Dashboard | High-level operational and purchasing summaries |
| Start Here | Workbook guidance and suggested workflow |
| Lists | Dropdown values used by data validation |
| Asset Register | Device identity, ownership, location, lifecycle and status |
| Component Register | Installed or tracked parts and component details |
| Ticket Log | Issue reporting, impact, diagnosis, assignment, resolution and closure |
| Service History | Repair, maintenance, parts replaced, costs, warranty claims and verification |
| Assignment History | Custody and asset handover records |
| Spare Stock | Consumables and spare-part quantities, reorder thresholds and stock value |
| PM Schedule | Preventive maintenance planning and completion tracking |
| Vendor & Warranty | Supplier, warranty and support-contract references |
| Purchase Planning | Future demand, target stock, estimated purchase quantity and cost |
| Purchase Requisition | Purchase requests, justification, approval, quotation and PO tracking |
| Purchase History | Orders, receipts, invoices, warranty dates and payment records |

### Technical infrastructure documentation

| Worksheet | Purpose |
|---|---|
| Infrastructure Overview | Summary of infrastructure scope, sites and service dependencies |
| Network Device Register | Router, switch, firewall, wireless and other network-device inventory |
| Server & VM Register | Physical server and virtual-machine inventory, roles and hosting references |
| CCTV & NVR Register | Camera, NVR and video-surveillance inventory |
| Application & Service Register | Application/service ownership, hosting, dependencies and support details |
| IP & VLAN Register | IP address and VLAN documentation references |
| Network Link Register | WAN, internet, fiber and inter-site connectivity references |
| Rack & Port Mapping | Rack, patch-panel, switch-port and connection mapping |
| Backup & Recovery Register | Backup scope, schedule, retention and recovery validation references |
| Configuration Backup Register | Configuration backup location, schedule and restore-check references |
| Credential Vault Reference | Reference to an approved password vault entry; not a password store |
| Technical Validation Log | Testing, validation evidence, result and follow-up records |
| Configuration Change Log | Change request, approval, implementation, rollback and verification records |
| License & Subscription | License, subscription, renewal and ownership tracking |
| Site & Location Register | Site, building, floor, room and location reference data |

## Suggested operating workflow

1. Set up the dropdown values in **Lists** and define consistent site and location names.
2. Register each physical asset in **Asset Register**. Use **Component Register** for parts that need separate lifecycle or service history.
3. Add technical details to the relevant infrastructure registers. Link records using stable Asset IDs, Device IDs, Service IDs and Site IDs.
4. Log reported incidents and service requests in **Ticket Log**. Keep the assigned owner, status, diagnosis, resolution and closure evidence current.
5. Record repair and maintenance work in **Service History** and planned maintenance in **PM Schedule**. Use **Assignment History** when custody changes.
6. Track consumables and spare parts in **Spare Stock**. Reconcile physical stock and record receipts, issues, returns and adjustments consistently.
7. Plan upcoming requirements in **Purchase Planning**, raise requests in **Purchase Requisition**, and record actual orders and receipts in **Purchase History**.
8. Document backup arrangements and recovery tests in **Backup & Recovery Register** and **Configuration Backup Register**. A recorded backup is not proof of recoverability; test restoration and record the result.
9. Record implementation and post-change checks in **Configuration Change Log** and **Technical Validation Log**.
10. Review the Dashboard periodically and investigate overdue tickets, maintenance, warranty renewals, low stock and incomplete validation.

## Important security and data-handling controls

- **Never enter actual passwords, API tokens, private keys, VPN secrets, SNMP communities, recovery codes or other secrets in this workbook.** The Credential Vault Reference sheet is only for a vault item/reference identifier and its approved owner.
- Do not publish real internal IP plans, public IPs tied to a live environment, hostnames, network diagrams, device configurations, backup files, customer records, employee personal data, vendor contracts, quotations or confidential company information.
- The public demo must use fictitious or sanitized data. Review every worksheet, hidden row/column, comment, hyperlink, formula and document property before publishing a modified copy.
- Store any live operational workbook in an access-controlled location with appropriate backup, version history and restricted permissions. The public GitHub copy is not suitable for live operational records.
- Give every asset, device, service, site, ticket and stock item a unique ID. Avoid relying on a serial number or hostname as the only internal identifier.
- Adapt approval limits, SLA targets, retention periods, access controls, procurement steps and financial controls to the organization's policies.
- Protect sensitive operational information in accordance with company policy and applicable law.

## Scope and limitations

- The Ticket Log provides basic issue and service-request tracking. It is not a complete ITIL service-management platform and does not by itself provide a full incident/problem/change workflow, automated SLA escalation, email notifications, role-based access control or audit-grade immutable history.
- A field for an approval, validation or recovery test does not mean that the activity has taken place. Keep evidence and approval references where required.
- Dashboard figures depend on correctly maintained source records and formulas. Validate calculations and dropdowns in your own Excel environment before operational use.
- The workbook is a template; tailor and test it before relying on it for business operations.

## Template status

This is a demonstration and documentation template. It should contain only fictitious or sanitized sample information when shared publicly. The presence of a field or workflow does not imply that a specific organization has formally adopted it or achieved a service-level, compliance or audit outcome.

---

Maintained as part of the [Enterprise IT Operations Portfolio](../../README.md).

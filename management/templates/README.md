# IT Asset & Service Management Workbook

This workbook is a reusable spreadsheet template for organizing IT assets, support tickets, maintenance records, stock movements and purchasing activity. It is designed as a practical starting point for an IT team, not as a claim that a particular organization has adopted this exact process.

## Workbook structure

The workbook contains 14 worksheets:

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

## Suggested operating workflow

1. Register each device in **Asset Register** and assign a unique Asset ID.
2. Record tracked parts in **Component Register** where component-level history is needed.
3. Log user-reported issues in **Ticket Log** and keep diagnosis, action, owner and closure evidence up to date.
4. Record repair and maintenance work in **Service History**. Use **Assignment History** whenever custody changes.
5. Track spare parts and consumables in **Spare Stock**. Record stock receipts, issues, returns and adjustments consistently.
6. Plan upcoming requirements in **Purchase Planning**. Enter the Stock Item ID exactly as it appears in Spare Stock; matching item details and stock figures are looked up automatically. Enter the target quantity and estimated unit price to calculate planned purchase quantity and cost.
7. Raise formal requests in **Purchase Requisition**, then record actual orders and receipts in **Purchase History**.
8. After receiving items, update **Spare Stock** and record the corresponding stock-entry reference in Purchase History.

## Important controls

- Give every asset and stock item a unique ID. Avoid using a serial number as the only internal identifier.
- Keep one row per asset, ticket, component, stock item, requisition line or purchase line, as appropriate.
- Use consistent date formats, status values and naming conventions.
- Record evidence and approval references where policy requires them.
- Reconcile physical stock periodically and investigate differences.
- Adapt SLA targets, approval limits, procurement steps, retention periods and financial controls to the organization's own policies.
- Do not store passwords, access tokens, private IP plans, customer records, employee personal data, quotations, contracts or confidential company information in a public copy of this workbook.
- Store the live operational workbook in an access-controlled location with appropriate backup and version history.

## Template status

This is a reusable, blank documentation template. It should be reviewed and tailored before operational use. The presence of a field or workflow in the workbook does not imply that a specific organization has formally adopted it or that a service-level, compliance or audit outcome has been achieved.

---

Maintained as part of the [Enterprise IT Operations Portfolio](../../README.md).

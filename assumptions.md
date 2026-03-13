## Assumptions (v1)

### Tenancy & Roles
- Each station belongs to exactly one organization; org can own many stations.
- Roles: Owner (org-wide), Area Manager (subset of stations, optional), Station Manager (single station), Sales Boy (assigned to one station).
- **Single-station orgs:** Owner + Station Manager; no Area Manager needed. Station Manager handles all daily operations.
- **Multi-station orgs:** Owner + optional Area Manager(s) + Station Managers per station.
- Access is RBAC; no cross-org access.
- Area Manager is **read-only oversight**—no approvals, no edits, just metrics viewing.

### Fuel & Pricing
- Fuel types per station are manually configured (e.g., Petrol, Diesel, Premium).
- Station manager sets/updates price per fuel; price changes are effective immediately.
- Sales boy enters price per litre when submitting nozzle readings (allows for mid-day price changes).
- No automatic price feeds in v1.

### Pumps, Tanks & Nozzles
- A station has multiple **tanks** (each tank holds one fuel type).
- Each tank connects to one or more **pumps/dispensers**.
- Each pump has 2+ **nozzles**.
- **Nozzle locking:** Once a sales boy submits readings for a nozzle in a shift, that nozzle is locked—no other sales boy can submit for the same nozzle in the same shift.
- Nozzle-to-sales-boy assignment is **not fixed**—any sales boy can submit any available nozzle.
- Station manager enters closing readings for all nozzles as part of daily report validation.

### Shifts (Not Days)
- Operations are tracked per **shift**, not per day.
- Shifts can be:
  - Single 24-hour shift (common)
  - Multiple shifts per day (e.g., Day 6AM-6PM, Night 6PM-6AM)
- Attendance is per shift, salary is per shift (not per day).
- Shift configuration is set per station.

### Sales Sessions
- Sales boy submits readings per nozzle (opening + closing + price).
- System calculates volume and expected amount.
- Sales boy provides payment breakdown: cash, UPI, card, loans/credit.
- Shortage = expected amount - total payments (attributed to sales boy as debt).
- Station manager approves/returns submissions.
- Approved sessions are final and update the database.

### Payments & Reconciliation
- Payment modes: Cash, UPI, Card, Credit/Loan (to customers).
- Card/UPI recorded as "expected"—actual settlement may be delayed.
- Shortages attributed to sales boy reduce their salary payable.
- Overages credited to station cash unless otherwise noted.
- We'll only show profits expenses and purchases in the dashboard.
  - Once we click on purchases we'll see the purchases history same with expenses
  - We don't show what we did with profits it can be highlited but should not be clickable.

### Credit to Customers (Loans)
- Sales boy can record credit given to customers during session submission.
- Can select existing customer or create new customer.
- New customers are added to DB only after station manager approves the session.
- Repayments recorded by station manager (at end of shift/day or whenever paid).
- No per-customer credit limits in v1 (free-form).
- Customer accounts have TTL—cleared after full repayment and inactivity period.

### Dip & Stock
- Dip readings are per **tank** (not per fuel type or nozzle).
- Dip entered by station manager after approving all sessions.
- Variance = Expected closing stock - Dip reading.
- Expected closing = Opening stock + Deliveries - Total sales.
- Variance > 10L triggers a flag/warning.
- Station manager must explain variance > 10L with a note.

### Stock Deliveries
- Logged by station manager when tanker arrives.
- Specifies tank, volume, supplier, invoice number.
- Immediately updates tank balance.

### Attendance
- Attendance is **per shift**, not per day.
- **Station manager controls attendance**—marks present/half/absent for each staff member.
- Sales boy can only view their attendance calendar (no self-marking).
- Half-shift supported for partial work.

### Salaries & Advances
- Simple salary model: fixed rate per shift.
- Payable = (Shifts worked × Per-shift rate) - Shortages - Advances.
- Advances recorded by station manager; automatically deducted from payable.
- Shortages from sales sessions automatically reduce salary payable.
- Station manager records salary payouts (no multi-step approvals).
- Owner/Area Manager can view salary summaries but not edit.

### Expenses & Bills
- Station manager logs expenses (maintenance, bills, salaries, supplies, other).
- Each expense has category, amount, payment mode, optional attachment.
- Expenses factor into daily report and profit calculations.

### Bank Balance
- Station manager manually enters current bank balance (from passbook/app).
- Recorded with daily report.
- No bank integration in v1; no automatic mismatch calculation in v1.

### Reporting
- Daily report per station per shift includes:
  - Fuel sales (volume, revenue by type)
  - Payment collection breakdown
  - Stock status with variance
  - Lubricant sales
  - Expenses
  - Shortages
  - Credits given/repaid
  - Bank balance
  - Attendance summary
- Station manager submits report—no further approval needed.
- Owner/Area Manager view reports (read-only).
- Exports: CSV (PDF optional later).

### Data & Ops
- All monetary amounts stored in INR as integer paise.
- Volumes stored as litres (integer or fixed-point decimal).
- Timezone: IST for display, UTC stored for audit.
- Soft deletes with audit trails; corrections are append-only.

### Mobile & Platform
- **Mobile-first** for all roles.
- Sales boy and Station Manager: Native mobile app (Android/iOS).
- Owner and Area Manager: Mobile app, tablet-friendly, optional web dashboard later.
- Offline support not required for v1 (assume internet available).
- English for v1; localization (Hindi, regional) in v2.

## Open Questions (Resolved)
- ✓ Nozzle-tank mapping: Yes, nozzle references tank.
- ✓ Partial approvals: No, whole-session approval only.
- ✓ Credit customer limits: Free-form in v1, no limits.
- ✓ Salary computation vs recording: Both—computed based on shifts/shortages/advances, payouts recorded.
- ✓ Languages: English v1, localization v2.
- ✓ Compliance: Standard audit logging; no formal cert needed for v1.

## Open Questions (Pending)
- Shift configuration UI: How does owner/manager define shift timings? (Single 24hr vs multiple shifts)
- Lubricant inventory management: Initial stock setup, reorder alerts?
- Notification channels: Push notifications, SMS, or both?
- Report retention: How long to keep historical reports?

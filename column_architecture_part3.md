# PetrolBook — Column Architecture Report (Part 3 — Final)

> Continuation: Tables 13–19

---

# Table 13: `stock_deliveries`

## 13.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

Unique fuel delivery record.

---

## 13.2 `station_id` (UUID, FK → stations)

Station-scoped. Which station received this delivery.

---

## 13.3 `tank_id` (UUID, FK → tanks)

**Why it exists:** Which specific underground tank received the fuel. Critical because a station may have multiple tanks of the same fuel type.

**Cross-table relationships:**
- `tanks.current_stock` → On delivery insert: `current_stock += volume`.
- `tanks.capacity` → Should validate `current_stock + volume <= capacity` (improvement).
- `dip_readings.tank_id` → After a delivery, the next dip reading's expected_volume should account for the delivery.

**Persona interactions:**
- **Manager:** Selects the tank on the delivery form. Sees current stock levels.
- **Owner:** Views delivery history.
- **Sales Boy:** Cannot access this.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /stations/{id}/stock-deliveries/` | Manager, Owner |
| READ | `GET /stations/{id}/stock-deliveries/` | Manager, Owner |

---

## 13.4 `fuel_type_id` (UUID, FK → fuel_types)

**Why it exists:** Denormalized from tank for easy filtering and reporting. Should always match `tanks.fuel_type_id`.

---

## 13.5 `volume` (INTEGER, litres)

**Why it exists:** How many litres were delivered.

**Cross-table relationships:**
- `tanks.current_stock` → Incremented by this amount on insert.
- `daily_reports.total_expenses` → Indirectly related: delivery cost is a business expense but tracked separately from operational expenses.

**Persona interactions:**
- **Manager:** Enters on the delivery form. Sees "12,000L added to Tank 1".

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On creation | Manager, Owner |
| READ | Delivery history | Manager, Owner |

---

## 13.6 `amount` (INTEGER, paise)

Cost of the delivery. What the station paid the supplier.

---

## 13.7 `invoice_number` (TEXT, nullable)

Supplier's invoice reference for accounting/audit.

---

## 13.8 `supplier` (TEXT, nullable)

Supplier name (e.g., "IOCL Depot", "BPCL Terminal").

---

## 13.9 `delivery_date` (DATE)

When the physical delivery happened. Defaults to today.

---

## 13.10 `created_by` (UUID, FK → app_users)

Who logged this delivery. Audit trail.

---

## 13.11 `created_at` (TIMESTAMPTZ)

Audit.

---

# Table 14: `lube_stock_deliveries`

Mirrors `stock_deliveries` but for lubricant items.

## 14.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

Unique lube delivery record.

---

## 14.2 `station_id` (UUID, FK → stations)

Station-scoped.

---

## 14.3 `item_id` (UUID, FK → lubricant_items)

**Why it exists:** Which lubricant product was restocked.

**Cross-table relationships:**
- `lubricant_items.stock_qty` → On insert: `stock_qty += quantity`.

**Persona interactions:**
- **Manager:** Selects the item on delivery form.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /stations/{id}/lube-deliveries/` | Manager, Owner |
| READ | Delivery history | Manager, Owner |

---

## 14.4 `quantity` (INTEGER)

Units received. Increments `lubricant_items.stock_qty`.

---

## 14.5–14.8 `amount`, `invoice_number`, `supplier`, `created_by`, `created_at`

Same purpose and behavior as `stock_deliveries` equivalents.

---

# Table 15: `credit_accounts`

## 15.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

**Why it exists:** Uniquely identifies a customer or entity who buys on credit.

**Cross-table relationships:**
- `credit_transactions.account_id` → All credit/repayment transactions for this customer.
- Referenced when Sales Boy enters a loan during shift report — they can select existing accounts or create new ones.

**Persona interactions:**
- **Sales Boy:** Selects an existing account or enters new customer details when recording credit in a shift report. Cannot access the debtors management page directly.
- **Manager:** Full CRUD on credit accounts. Views outstanding balances. Collects repayments.
- **Owner:** Views credit exposure across stations.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /stations/{id}/credit-accounts/` | Sales Boy (during shift), Manager, Owner |
| READ | `GET /stations/{id}/credit-accounts/` | Manager, Owner |
| UPDATE | `PATCH /credit-accounts/{id}/` | Manager, Owner |

---

## 15.2 `station_id` (UUID, FK → stations)

Station-scoped. A customer's credit account is at a specific station.

---

## 15.3 `name` (TEXT)

Customer name. Searchable in the debtors page.

---

## 15.4 `phone` (TEXT, nullable)

Customer phone. Optional. Displayed in account detail for Manager to contact.

---

## 15.5 `vehicle_number` (TEXT, nullable)

**Why it exists:** Indian petrol pump customers are often identified by their vehicle registration number (e.g., "KA 01 AB 1234"). This is searchable in the debtors page.

**Cross-table relationships:** No FKs. Search/filter field.

**Persona interactions:**
- **Sales Boy:** Enters when creating a new credit account during a shift.
- **Manager:** Uses to search for customers.

---

## 15.6 `outstanding` (INTEGER, paise)

**Why it exists:** Running balance of how much the customer owes. THE core business metric for credit management.

**Cross-table relationships:**
- `credit_transactions (credit)` → On shift approval, credit txns increase this: `outstanding += txn.amount`.
- `credit_transactions (repayment)` → On repayment collection, decreases this: `outstanding -= txn.amount`.
- `Owner Dashboard` → `totalCredit` = SUM of all outstanding across all credit accounts.

**Persona interactions:**
- **Sales Boy:** Cannot modify directly.
- **Manager:** Views on debtors page. Decrements by collecting payments. Cannot manually edit (must go through transaction flow for audit trail).
- **Owner:** Sees total credit exposure on dashboard.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| AUTO-INCREMENT | On shift approval (credit txn approved) | System |
| AUTO-DECREMENT | On repayment collection | System |
| READ | Debtors page, Owner dashboard | Manager, Owner |

---

## 15.7 `created_at` (TIMESTAMPTZ)

Audit.

---

# Table 16: `credit_transactions`

## 16.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

Unique transaction record.

---

## 16.2 `account_id` (UUID, FK → credit_accounts)

**Why it exists:** Links to the customer's credit account. All transactions for a customer are accessed via this FK.

**Cross-table relationships:**
- `credit_accounts.outstanding` → Modified by this transaction on approval/collection.
- Transaction history list on the account detail sheet.

---

## 16.3 `session_id` (UUID, FK → sales_sessions, NULLABLE)

**Why it exists:** If this is a credit given during a shift, links to that shift report. NULL for repayments (which are standalone Manager actions).

**Cross-table relationships:**
- `sales_sessions.id` → On shift approval, all credit_transactions with this session_id get approved.
- `sales_sessions.total_loans` → SUM of credit transaction amounts for this session.

---

## 16.4 `txn_type` (ENUM: credit, repayment)

**Why it exists:** Distinguishes money going out (credit/loan given to customer) from money coming back in (repayment).

**Cross-table relationships:**
- `credit` → Increases `credit_accounts.outstanding`.
- `repayment` → Decreases `credit_accounts.outstanding`.

**Persona interactions:**
- **Sales Boy:** Creates `credit` type transactions during shift reports.
- **Manager:** Creates `repayment` type transactions when collecting payments.

---

## 16.5 `amount` (INTEGER, paise)

The transaction amount. For credit: how much was loaned. For repayment: how much was collected.

**Cross-table relationships:**
- `credit_accounts.outstanding` → Modified by this amount.
- `sales_sessions.total_loans` → SUM of credit amounts for the session.
- `daily_reports.total_credit_given` → SUM of credit amounts from approved sessions.

---

## 16.6 `payment_mode` (TEXT, nullable)

For repayments: how the payment was received (Cash, UPI, Card). NULL for credit type.

---

## 16.7 `description` (TEXT, nullable)

Optional note (e.g., "Monthly fuel for delivery truck fleet").

---

## 16.8 `status` (TEXT, default 'pending')

**Why it exists:** Credit transactions start as `pending` when submitted in a shift report. Move to `approved` when the Manager approves the shift. This prevents premature outstanding updates.

**Cross-table relationships:**
- `sales_sessions.status` → When session moves to `approved`, all its credit_transactions also move to `approved`.
- `credit_accounts.outstanding` → Only updated when status changes to `approved`.

---

## 16.9 `created_by` (UUID, FK → app_users)

Who created this transaction. Sales Boy for credits, Manager for repayments.

---

## 16.10 `created_at` (TIMESTAMPTZ)

Audit. Also used for transaction history display (sorted by created_at desc).

---

# Table 17: `expenses`

## 17.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

Unique expense record.

---

## 17.2 `station_id` (UUID, FK → stations)

Station-scoped.

---

## 17.3 `category` (TEXT)

**Why it exists:** Expense categorization for reporting (salary_payout, electricity_bill, maintenance, supplies, other).

**Cross-table relationships:** No FKs. Used for expense reports and filtering.

**Persona interactions:**
- **Manager:** Selects from predefined categories when adding an expense.

---

## 17.4 `description` (TEXT, nullable)

Free-text description (e.g., "December electricity bill").

---

## 17.5 `amount` (INTEGER, paise)

How much was spent.

**Cross-table relationships:**
- `daily_reports.total_expenses` → SUM of expense amounts for `expense_date = report_date`.

---

## 17.6 `payment_mode` (TEXT)

How the expense was paid (cash, bank_transfer, upi).

---

## 17.7 `expense_date` (DATE)

**Why it exists:** When the expense was incurred. Used by the daily report cron to match expenses to the correct date.

**Cross-table relationships:**
- `daily_reports.report_date` → Cron matches `expense_date = report_date` to sum expenses into the daily report.

---

## 17.8 `staff_id` (UUID, FK → app_users, nullable)

**Why it exists:** If the expense is a salary payout, this links to the specific staff member. Used for per-person payroll tracking.

---

## 17.9 `created_by` (UUID, FK → app_users)

Who logged this expense. Audit trail.

---

## 17.10 `created_at` (TIMESTAMPTZ)

Audit.

**Operations on expenses:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /stations/{id}/expenses/` | Manager, Owner |
| READ | `GET /stations/{id}/expenses/` | Manager, Owner |
| UPDATE | `PATCH /expenses/{id}/` | Manager, Owner |
| DELETE | `DELETE /expenses/{id}/` | Manager, Owner |

---

# Table 18: `attendance`

## 18.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

Unique attendance record.

---

## 18.2 `station_id` (UUID, FK → stations)

Station-scoped.

---

## 18.3 `user_id` (UUID, FK → app_users)

**Why it exists:** Whose attendance is being tracked.

**Cross-table relationships:**
- `app_users.name` → Joined for display in the attendance marking UI.
- `user_roles` → Only users with `role = 'sales_boy'` at this station are listed for attendance.
- `sales_sessions.user_id` → Cross-reference: if a Sales Boy submitted a shift report today, they were clearly present.

**Persona interactions:**
- **Manager:** Marks attendance for all Sales Boys daily. Sees checkboxes per person.
- **Sales Boy:** Can view their own attendance history.

---

## 18.4 `attendance_date` (DATE)

**Why it exists:** Which day this attendance record is for. Combined with station_id and user_id forms a UNIQUE constraint — one record per person per day per station.

---

## 18.5 `status` (ENUM: present, half_day, absent)

The attendance status. Three states matching Indian labor practice.

---

## 18.6 `marked_by` (UUID, FK → app_users)

Who marked this attendance. Always the Manager.

---

## 18.7 `created_at` (TIMESTAMPTZ)

Audit.

**Operations on attendance:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /stations/{id}/attendance/` (bulk upsert for all staff) | Manager, Owner |
| READ | `GET /stations/{id}/attendance/?date=YYYY-MM-DD` | Manager, Owner, Self |
| UPDATE | `PATCH /attendance/{id}/` | Manager, Owner |

---

# Table 19: `daily_reports`

## 19.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

Unique daily report record.

---

## 19.2 `station_id` (UUID, FK → stations)

**Why it exists:** One daily report per station per day.

**Cross-table relationships:**
- `stations.id` → Parent. UNIQUE(station_id, report_date) ensures no duplicates.
- `stations.org_id` → Owner queries `daily_reports` via stations in their org for the cross-station dashboard.

---

## 19.3 `report_date` (DATE)

**Why it exists:** Which business day this report covers. The cron job uses `CURRENT_DATE - 1` (yesterday).

**Cross-table relationships:**
- `sales_sessions.shift_start::date` → Sessions matching this date and `status = 'approved'` are aggregated.
- `expenses.expense_date` → Expenses matching this date are summed.

---

## 19.4 `total_fuel_sales` (INTEGER, paise)

**Why it exists:** SUM of all `sales_sessions.total_fuel_sales` for approved sessions on this date. The big revenue number.

**Cross-table relationships:**
- Source: `SUM(ss.total_fuel_sales)` from approved sessions.
- Feeds: Owner dashboard "Revenue" metric.

---

## 19.5 `total_lube_sales` (INTEGER, paise)

SUM of approved `sales_sessions.total_lube_sales`. Combined with fuel for total revenue.

---

## 19.6 `total_cash` (INTEGER, paise)

SUM of approved `sales_sessions.cash_collected`. How much physical cash was collected.

---

## 19.7 `total_upi` (INTEGER, paise)

SUM of approved `sales_sessions.upi_collected`.

---

## 19.8 `total_card` (INTEGER, paise)

SUM of approved `sales_sessions.card_collected`.

---

## 19.9 `total_credit_given` (INTEGER, paise)

SUM of approved `sales_sessions.total_loans`. How much was loaned to customers today.

---

## 19.10 `total_expenses` (INTEGER, paise)

**Why it exists:** SUM of `expenses.amount` for `expense_date = report_date`. Sourced from a different table than sessions.

**Cross-table relationships:**
- `expenses` → Summed by expense_date.
- Used to calculate net balance: [(total_cash + total_upi + total_card) - total_expenses](file:///Users/dev/Desktop/station-connect-app/src/types/index.ts#128-135).

---

## 19.11 `bank_balance` (INTEGER, paise, nullable)

**Why it exists:** The actual bank account balance for this day, entered manually by the Manager via the Bank Balance tab. This is independent of the auto-generated figures.

**Cross-table relationships:**
- No FK. Manager-entered value preserved across cron runs (cron uses COALESCE to not overwrite).

**Persona interactions:**
- **Manager:** Enters this daily on the Bank Balance tab.
- **Owner:** Sees this as the reconciled bank figure on their dashboard.
- **Sales Boy:** No access.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | Manager enters via Bank Balance tab (upsert into daily_reports) | Manager, Owner |
| READ | Daily Summary tab, Owner dashboard | Manager, Owner |
| PRESERVE | Cron job does NOT overwrite if already set | System |

---

## 19.12 `bank_balance_note` (TEXT, nullable)

Optional note about the bank balance (e.g., "Includes ₹50K cash deposit from yesterday").

---

## 19.13 `status` (TEXT, default 'draft')

**Why it exists:** Tracks how this report was generated.
- `'draft'` — Manager created/saved manually (bank balance only)
- `'auto_generated'` — Created by the nightly cron job

**Cross-table relationships:** Used by frontend to distinguish machine-generated reports from partial manual saves.

---

## 19.14 `submitted_by` (UUID, FK → app_users, nullable)

Who finalized/created this report. NULL for cron-generated reports.

---

## 19.15 `submitted_at` (TIMESTAMPTZ, nullable)

When the report was finalized. Auto-set by cron or manual save.

---

## 19.16 `created_at` (TIMESTAMPTZ)

Audit. When the row was first inserted.

**Operations on daily_reports:**
| Op | Endpoint | Who |
|---|---|---|
| AUTO-CREATE | Nightly cron (UPSERT) | System |
| MANUAL UPSERT | Bank Balance save (partial) | Manager, Owner |
| READ | `GET /stations/{id}/daily-reports/` | Manager, Owner |
| READ (cross-station) | `GET /org/{id}/daily-reports/` | Owner |
| UPDATE | Never manually updated (cron overwrites nightly) | System |

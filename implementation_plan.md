# PetrolBook — Production Backend Technical Design

> A comprehensive, unambiguous specification for rebuilding the PetrolBook backend in Python. Every feature, business rule, and data relationship from the working prototype is documented here.

---

## 1. System Overview

PetrolBook is a mobile-first operations management system for Indian petrol pump stations. It digitizes the daily `Roznama` (daily report) workflow:

1. **Sales Boys** submit Shift Reports (nozzle readings, cash, UPI, card, credit, dip readings, lubricant sales)
2. **Managers** approve/reject Shift Reports, manage stock, expenses, attendance, credit accounts
3. **Owners** view consolidated Daily Reports across multiple stations
4. A **nightly cron job** auto-generates Daily Reports from approved Shift Reports

---

## 2. Domain Model — Entity Relationships

```mermaid
erDiagram
    Organization ||--o{ Station : "owns"
    Organization ||--o{ UserRole : "scopes"
    Station ||--o{ FuelType : "defines"
    Station ||--o{ Tank : "has"
    Station ||--o{ Nozzle : "has"
    Station ||--o{ LubricantItem : "stocks"
    Station ||--o{ ShiftReport : "receives"
    Station ||--o{ DailyReport : "generates"
    Station ||--o{ Expense : "incurs"
    Station ||--o{ Attendance : "tracks"
    Station ||--o{ CreditAccount : "manages"
    
    FuelType ||--o{ Tank : "stored in"
    Tank ||--o{ Nozzle : "feeds"
    Tank ||--o{ StockDelivery : "receives"
    Tank ||--o{ DipReading : "measured by"

    Nozzle ||--o{ NozzleReading : "read in"

    AppUser ||--o{ UserRole : "assigned"
    AppUser ||--o{ ShiftReport : "submits"

    ShiftReport ||--o{ NozzleReading : "contains"
    ShiftReport ||--o{ LubeSale : "contains"
    ShiftReport ||--o{ CreditTransaction : "contains"
    ShiftReport ||--o{ DipReading : "optionally linked"

    LubricantItem ||--o{ LubeSale : "sold as"
    LubricantItem ||--o{ LubeStockDelivery : "restocked by"

    CreditAccount ||--o{ CreditTransaction : "tracks"
```

---

## 3. Hierarchical Domain Model — Who Contains Whom

### 3.1 Station Setup Hierarchy

```
Organization
└── Station
    ├── FuelType[]          (e.g., "Petrol", "Diesel", "XP95")
    │   └── current_price   (in paise, e.g., 10450 = ₹104.50)
    │
    ├── Tank[]              (physical underground tanks)
    │   ├── fuel_type_id    → links to exactly ONE FuelType
    │   ├── capacity        (max litres)
    │   └── current_stock   (current litres)
    │
    ├── Pump[]              (logical grouping by pump_number)
    │   └── Nozzle[]        (physical dispensing points)
    │       ├── pump_number
    │       ├── nozzle_number
    │       ├── tank_id         → links to ONE Tank
    │       ├── fuel_type_id    → inherited from the linked Tank
    │       └── last_closing_reading  (the chain anchor)
    │
    └── LubricantItem[]     (e.g., "Castrol 1L", "Shell 500ml")
        ├── price           (per unit, in paise)
        ├── stock_qty       (units on hand)
        └── unit            (display label, e.g., "1L", "500ml")
```

> [!IMPORTANT]
> **Nozzles in the same pump can point to different tanks.** Example: Pump 1 has Nozzle 1 → Petrol Tank, Nozzle 2 → Diesel Tank. This is a real-world configuration in Indian pumps with multi-product dispensers.

### 3.2 People Hierarchy

```
AppUser (phone-based, OTP login)
└── UserRole[]
    ├── org_id          → which Organization
    ├── station_id      → which Station (NULL for org-wide roles like Owner)
    ├── role            → enum: owner | area_manager | station_manager | sales_boy
    └── salary_per_shift (in paise)
```

> [!IMPORTANT]
> **A single user can have multiple roles** across different stations or even the same station. Example: A person can be `station_manager` at Station A and `sales_boy` at Station B. The app presents a role-selection screen after login.

---

## 4. Permission System — Modular & Composable

### 4.1 Design Principle

Every action in the system is a **module** (a discrete capability). Roles inherit permissions hierarchically:

```
owner ⊇ area_manager ⊇ station_manager ⊇ sales_boy
```

**The Owner can do everything the Manager can do. The Manager can do everything the Sales Boy can do.**

### 4.2 Permission Matrix

| Module | sales_boy | station_manager | area_manager | owner |
|---|:---:|:---:|:---:|:---:|
| Submit Shift Report | ✅ | ✅ | ✅ | ✅ |
| View own submissions | ✅ | ✅ | ✅ | ✅ |
| Approve/Reject Shift Reports | ❌ | ✅ | ✅ | ✅ |
| Edit & return Shift Reports | ❌ | ✅ | ✅ | ✅ |
| Record Dip Reading (standalone) | ❌ | ✅ | ✅ | ✅ |
| Add Fuel Stock Delivery | ❌ | ✅ | ✅ | ✅ |
| Add Lubricant Stock | ❌ | ✅ | ✅ | ✅ |
| Add Expense | ❌ | ✅ | ✅ | ✅ |
| Mark Attendance | ❌ | ✅ | ✅ | ✅ |
| Manage Credit Accounts | ❌ | ✅ | ✅ | ✅ |
| Collect Credit Repayments | ❌ | ✅ | ✅ | ✅ |
| Update Bank Balance | ❌ | ✅ | ✅ | ✅ |
| Configure Station (pumps, nozzles, fuel types) | ❌ | ✅ | ✅ | ✅ |
| Manage Staff (add/edit/remove sales boys) | ❌ | ✅ | ✅ | ✅ |
| View Daily Reports | ❌ | ✅ | ✅ | ✅ |
| View cross-station reports | ❌ | ❌ | ✅ | ✅ |
| Create/Manage Stations | ❌ | ❌ | ❌ | ✅ |
| Create/Manage Organizations | ❌ | ❌ | ❌ | ✅ |

### 4.3 Implementation: Permission Decorators (Python)

```python
# Every API endpoint is decorated with required permission
@require_permission("submit_shift_report")
def submit_shift_report(request, station_id):
    ...

@require_permission("approve_shift_report")
def approve_shift_report(request, station_id, report_id):
    ...
```

A `permissions` table maps `role → module`:
```sql
CREATE TABLE permissions (
    role        app_role NOT NULL,
    module      TEXT NOT NULL,     -- e.g., "submit_shift_report"
    PRIMARY KEY (role, module)
);
```

This allows adding new permissions or assigning existing modules to new roles **without code changes** — just insert a row.

---

## 5. Core Modules — Complete Specification

### Module 1: Authentication

| Field | Detail |
|---|---|
| Method | Phone + OTP (SMS) |
| Phone format | E.164 (`+919876543210`) |
| Session | JWT token (access + refresh) |
| Provider | Supabase Auth (current), replaceable with any SMS gateway |

**Flow:**
1. User enters phone → backend sends OTP
2. User enters OTP → backend verifies → returns JWT
3. App loads `app_users` profile + all `user_roles`
4. User selects active role → app scopes all queries to that station

### Module 2: Station Setup

**Entities:** Organization, Station, FuelType, Tank, Nozzle, LubricantItem

**Business Rules:**
- Each Station belongs to exactly one Organization
- FuelTypes are station-specific (different stations can have different pricing)
- Prices stored in **paise** (integer) to avoid floating-point errors. `10450 = ₹104.50`
- Tanks are linked to exactly one FuelType
- Nozzles are linked to exactly one Tank (and inherit the FuelType)
- [Pump](file:///Users/dev/Desktop/station-connect-app/src/pages/manager/ManagerConfig.tsx#128-132) is NOT a separate table — it's a logical grouping by `pump_number` on the Nozzle
- LubricantItems have `stock_qty` (integer count of units) and `price` (in paise)

**API Endpoints:**
```
POST   /stations/                          # Create station
GET    /stations/{id}/                      # Get station details
PATCH  /stations/{id}/                      # Update station

POST   /stations/{id}/fuel-types/           # Add fuel type
PATCH  /fuel-types/{id}/                    # Update price/name
DELETE /fuel-types/{id}/                    # Remove fuel type

POST   /stations/{id}/tanks/               # Add tank
PATCH  /tanks/{id}/                        # Update tank

POST   /stations/{id}/nozzles/             # Add nozzle
PATCH  /nozzles/{id}/                      # Update nozzle (re-assign tank)

POST   /stations/{id}/lubricant-items/     # Add lubricant item
PATCH  /lubricant-items/{id}/              # Update item
```

### Module 3: Shift Reports (Sales Sessions)

The core transactional module. A Shift Report is the atomic unit of accountability.

**Entities:** ShiftReport (sales_sessions), NozzleReading, LubeSale, CreditTransaction, DipReading

**Shift Report Lifecycle:**
```
draft → submitted → approved
                  → returned → (Sales Boy edits) → submitted (re-enters cycle)
                  → rejected (terminal)
```

**What a Shift Report contains:**
```
ShiftReport
├── shift_start, shift_end      (timestamps set by Sales Boy)
├── NozzleReading[]
│   ├── nozzle_id
│   ├── opening_reading         (pre-filled from nozzle.last_closing_reading)
│   ├── closing_reading         (entered by Sales Boy)
│   ├── volume                  (= closing - opening, in litres)
│   ├── fuel_price              (price at time of shift, in paise)
│   ├── amount                  (= volume × fuel_price, in paise)
│   └── bill_photo_url          (optional photo proof)
│
├── DipReading[] (optional)
│   ├── tank_id
│   ├── dip_volume              (manually measured litres)
│   ├── expected_volume         (calculated from tank stock)
│   └── variance                (= dip_volume - expected_volume)
│
├── LubeSale[]
│   ├── item_id
│   ├── quantity                (units sold)
│   └── price                   (price per unit at time of sale, paise)
│
├── CreditTransaction[] (loans given to customers)
│   ├── account_id              (linked to CreditAccount, or created on-the-fly)
│   ├── amount                  (paise)
│   └── description
│
├── Payment Summary
│   ├── cash_collected          (paise)
│   ├── upi_collected           (paise)
│   └── card_collected          (paise)
│
└── Calculated Fields
    ├── total_fuel_sales         (SUM of nozzle amounts)
    ├── total_lube_sales         (SUM of lube sale amounts)
    ├── total_loans              (SUM of credit transactions)
    ├── total_expected           (fuel + lube)
    ├── total_collected          (cash + UPI + card + loans)
    └── shortage_amount          (expected - collected, if negative)
```

**Business Rules:**
1. **Opening Reading:** Auto-filled from `nozzle.last_closing_reading`. If Sales Boy changes it, the system accepts it silently (disputes are handled offline)
2. **On Submit:** `nozzle.last_closing_reading` is updated to the submitted closing reading. This creates the continuous chain for the next shift
3. **Fuel Price Snapshot:** The fuel price at time of shift is stored in `nozzle_readings.fuel_price`, not looked up from `fuel_types.current_price`. This ensures historical accuracy if prices change
4. **On Manager Approval:**
   - ShiftReport.status → `approved`
   - All CreditTransactions in this report: `status` → `approved`, `credit_accounts.outstanding` += amount
   - All LubeSales in this report: `lubricant_items.stock_qty` -= quantity (**auto-deduction**)
5. **On Manager Return:** ShiftReport.status → `returned`, Sales Boy can edit and resubmit
6. **On Edit & Resubmit:** All related records (nozzle_readings, lube_sales, dip_readings, credit_transactions) are **deleted and re-inserted** (clean slate)

**API Endpoints:**
```
POST   /stations/{id}/shift-reports/           # Submit new shift report
GET    /stations/{id}/shift-reports/           # List shift reports (filterable by status, date)
GET    /shift-reports/{id}/                    # Get shift report detail
PATCH  /shift-reports/{id}/                    # Edit & resubmit (only if status = returned)
POST   /shift-reports/{id}/approve/            # Manager approves
POST   /shift-reports/{id}/return/             # Manager returns with reason
POST   /shift-reports/{id}/reject/             # Manager rejects (terminal)
```

### Module 4: Inventory Management

#### 4a. Fuel Stock (Tank Deliveries)

**Entity:** StockDelivery

When tanker delivers fuel:
```
StockDelivery
├── tank_id
├── volume          (litres received)
├── amount          (cost in paise)
├── invoice_number
├── supplier
├── delivery_date
└── created_by      (who logged it — Manager)
```

**On insert:** `tank.current_stock` += volume

#### 4b. Lubricant Stock

**Entity:** LubeStockDelivery

When lubricant stock arrives:
```
LubeStockDelivery
├── item_id
├── quantity        (units received)
├── amount          (cost in paise)
├── invoice_number
├── supplier
└── created_by      (Manager)
```

**On insert:** `lubricant_items.stock_qty` += quantity

> [!IMPORTANT]
> **Sales Boys can report lubricant sales in their Shift Report.** But the actual `stock_qty` deduction happens ONLY when the Manager **approves** the Shift Report. This prevents premature stock deduction if the report is returned or rejected.

**API Endpoints:**
```
POST   /stations/{id}/stock-deliveries/        # Add fuel delivery
POST   /stations/{id}/lube-deliveries/         # Add lube delivery
GET    /stations/{id}/lubricant-items/          # View lube stock (with low-stock alerts)
```

### Module 5: Credit & Debtors

**Entities:** CreditAccount, CreditTransaction

Two types of debtors:
1. **Customer Debtors** — tracked via `credit_accounts` + `credit_transactions`
2. **Staff Debtors** — tracked via `shift_reports.shortage_amount` (when collected < expected)

**CreditAccount:**
```
CreditAccount
├── name
├── phone
├── vehicle_number
└── outstanding      (running balance in paise)
```

**CreditTransaction types:**
- `credit` — loan given during a shift (Sales Boy creates, Manager approves)
- `repayment` — payment collected (Manager creates directly)

**Business Rules:**
1. When Sales Boy submits a Shift Report with credit transactions, they are in `status = 'pending'`
2. On Manager approval: credit txns move to `approved`, `credit_accounts.outstanding` increases
3. Repayments: Manager collects payment → inserts a `repayment` txn → decreases `outstanding`
4. Repayment amount cannot exceed `outstanding`

**API Endpoints:**
```
GET    /stations/{id}/credit-accounts/         # List all debtors
GET    /credit-accounts/{id}/transactions/     # Transaction history
POST   /credit-accounts/{id}/collect-payment/  # Record repayment
GET    /stations/{id}/staff-debts/             # Staff shortages
POST   /shift-reports/{id}/collect-shortage/   # Collect staff shortage
```

### Module 6: Expenses

**Entity:** Expense

```
Expense
├── category         (salary_payout | electricity_bill | maintenance | supplies | other)
├── description
├── amount           (paise)
├── payment_mode     (cash | bank_transfer | upi)
├── expense_date
├── staff_id         (optional, if expense is against a specific staff)
└── created_by
```

**API Endpoints:**
```
POST   /stations/{id}/expenses/                # Add expense
GET    /stations/{id}/expenses/                # List expenses (filterable by date)
```

### Module 7: Attendance

**Entity:** Attendance

```
Attendance
├── user_id
├── attendance_date
├── status           (present | half_day | absent)
├── marked_by        (Manager who marked it)
└── UNIQUE(station_id, user_id, attendance_date)
```

**API Endpoints:**
```
POST   /stations/{id}/attendance/              # Mark attendance (bulk)
GET    /stations/{id}/attendance/              # Get attendance for date
```

### Module 8: Daily Report Consolidation (Roznama)

**Entity:** DailyReport

Auto-generated nightly by cron. Aggregates all **approved** Shift Reports for a given station+date.

**DailyReport contains:**
```
DailyReport
├── report_date
├── station_id
│
├── Fuel Volumes (NEW — not in prototype)
│   ├── per_nozzle_volumes  (JSONB — per-nozzle breakdown)
│   ├── per_fuel_volumes    (JSONB — per-fuel-type totals)
│   └── total_volume        (total litres across all fuel types)
│
├── Financial Summary
│   ├── total_fuel_sales    (paise)
│   ├── total_lube_sales    (paise)
│   ├── total_cash          (paise)
│   ├── total_upi           (paise)
│   ├── total_card          (paise)
│   ├── total_credit_given  (paise)
│   ├── total_expenses      (paise)
│   └── bank_balance        (entered by Manager separately, paise)
│
├── status                  ('auto_generated')
└── UNIQUE(station_id, report_date)
```

> [!IMPORTANT]
> **Key improvement over prototype:** The Daily Report now includes **per-nozzle and per-fuel-type volume breakdowns** in a JSONB column, so the Owner can see exactly how many litres of Petrol vs Diesel were sold, not just the monetary totals.

**Cron Job Logic (runs at 2 AM IST nightly):**
1. For each station:
   - Find all `approved` ShiftReports where `shift_start::date = yesterday`
   - SUM all NozzleReading volumes grouped by fuel_type → store as `per_fuel_volumes`
   - SUM all NozzleReading volumes per nozzle → store as `per_nozzle_volumes`
   - SUM all financial fields from ShiftReports
   - SUM all Expenses for the date
   - Preserve any `bank_balance` the Manager already entered
   - UPSERT into `daily_reports`
2. If no approved sessions exist, still create the row with zeroes + bank_balance (if entered)
3. Late approvals (Manager approves a report the next day) → data appears in the **next** cron run's date, NOT retroactively

**API Endpoints:**
```
GET    /stations/{id}/daily-reports/           # List daily reports (paginated)
GET    /daily-reports/{id}/                    # Single report detail
GET    /org/{id}/daily-reports/                # Cross-station daily reports (Owner)
```

---

## 6. Improvements Over the Prototype

| # | Issue in Prototype | Fix in Production |
|---|---|---|
| 1 | All monetary values stored inconsistently (some paise, some rupees) | **All amounts in paise (integer)** — conversion to ₹ only at API response layer |
| 2 | Lube stock deduction is manual (trigger-based, fragile) | **Atomic deduction inside approval transaction** — if approval fails, stock isn't touched |
| 3 | Credit outstanding updated via separate frontend call (race condition) | **Single DB transaction** on approval updates both credit_txn status and outstanding |
| 4 | Daily Report only has monetary totals | **Add JSONB columns for per-nozzle and per-fuel volume breakdowns** |
| 5 | No audit trail for price changes | **Add `fuel_price_history` table** — log every price change with timestamp |
| 6 | Frontend calculates totals (fragile, inconsistent) | **Backend calculates all totals** in the API response — frontend only displays |
| 7 | No API versioning | **Version all endpoints under `/api/v1/`** |
| 8 | No rate limiting or request validation | **Use Django REST Framework serializers** for input validation, throttling |
| 9 | RLS policies are broad (station-level) | **Fine-grained permission decorators per module** (see Section 4) |
| 10 | No pagination on any list endpoint | **Cursor-based pagination** on all list endpoints |
| 11 | Bill photo stored in Supabase Storage (tightly coupled) | **Abstract to a Storage interface** — S3, R2, or local filesystem |
| 12 | [Pump](file:///Users/dev/Desktop/station-connect-app/src/pages/manager/ManagerConfig.tsx#128-132) is a virtual concept (just a number on Nozzle) | Keep it virtual but **add validation** that pump_number + nozzle_number is unique per station |

---

## 7. Tech Stack (Recommended)

| Layer | Technology | Why |
|---|---|---|
| Language | Python 3.12+ | User's 7-year expertise |
| Framework | Django + Django REST Framework | Battle-tested, built-in ORM, admin panel, serializers |
| Database | PostgreSQL 15+ | ACID, JSONB, pg_cron, mature |
| Auth | Django + `djangorestframework-simplejwt` | Phone+OTP with JWT tokens |
| Task Queue | Celery + Redis (or Django-Q2) | For cron jobs (daily report) and async tasks |
| File Storage | S3-compatible (AWS S3, Cloudflare R2) | Bill photos, invoice uploads |
| Deployment | Docker + any cloud (Railway, Render, EC2) | Containerized for portability |

---

## 8. Project Structure (Backend Repo)

```
petrolbook-backend/
├── config/                    # Django project settings
│   ├── settings/
│   │   ├── base.py
│   │   ├── dev.py
│   │   └── prod.py
│   ├── urls.py
│   └── celery.py
│
├── apps/
│   ├── auth/                  # Module 1: Phone OTP + JWT
│   │   ├── models.py          # AppUser
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── permissions.py     # Role-based permission decorators
│   │
│   ├── stations/              # Module 2: Station Setup
│   │   ├── models.py          # Organization, Station, FuelType, Tank, Nozzle, LubricantItem
│   │   ├── serializers.py
│   │   └── views.py
│   │
│   ├── shifts/                # Module 3: Shift Reports
│   │   ├── models.py          # ShiftReport, NozzleReading, LubeSale
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── services.py        # Approval logic (atomic transaction)
│   │
│   ├── inventory/             # Module 4: Fuel + Lube Stock
│   │   ├── models.py          # StockDelivery, LubeStockDelivery
│   │   ├── serializers.py
│   │   └── views.py
│   │
│   ├── credits/               # Module 5: Credit & Debtors
│   │   ├── models.py          # CreditAccount, CreditTransaction
│   │   ├── serializers.py
│   │   └── views.py
│   │
│   ├── expenses/              # Module 6
│   │   ├── models.py
│   │   └── views.py
│   │
│   ├── attendance/            # Module 7
│   │   ├── models.py
│   │   └── views.py
│   │
│   └── reports/               # Module 8: Daily Reports
│       ├── models.py
│       ├── views.py
│       └── tasks.py           # Celery task for nightly cron
│
├── manage.py
├── requirements.txt
├── Dockerfile
└── README.md
```

---

## 9. First-Day Onboarding

When a new station is added:
1. Create Organization (if first station)
2. Create Station → Create FuelTypes → Create Tanks → Create Nozzles
3. **Manually set each nozzle's `last_closing_reading`** to the current physical meter reading
4. Add LubricantItems with initial `stock_qty`
5. Add staff (create AppUsers + assign UserRoles)
6. First Shift Report will pick up the seeded nozzle readings as opening values
7. First Daily Report auto-generates the next morning

> [!CAUTION]
> Without seeding `last_closing_reading`, the first Sales Boy will see `0` as their opening reading, which will produce wildly incorrect volume calculations.

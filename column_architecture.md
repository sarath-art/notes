# PetrolBook — Column-Level Architecture Report

> For every column in every table: why it exists, how it connects to the entire system, who touches it, and every operation possible on it.

---

# Table 1: `organizations`

## 1.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

**Why it exists:** Uniquely identifies an organization (a business entity that owns one or more petrol stations). This is the top-level tenant boundary — all data in the system ultimately traces back to an organization.

**Cross-table relationships:**
- `stations.org_id` → Every station belongs to exactly one organization. The `org_id` on stations is the FK that creates the one-to-many ownership chain.
- `user_roles.org_id` → Every user role assignment is scoped to an organization. This is what determines "who works for whom." Without this link, there's no way to know which users belong to which business.
- `daily_reports` → Indirectly connected via `stations`. When the Owner views cross-station reports, the query filters `stations WHERE org_id = X`, then fetches `daily_reports` for those station IDs.

**Persona interactions:**
- **Sales Boy:** Never sees or interacts with this value directly. Their world is scoped to a station, not an org.
- **Station Manager:** Never interacts directly. The org_id is implicit in their station assignment.
- **Area Manager:** Uses org_id to scope their cross-station views (all stations in this org).
- **Owner:** This is THEIR org. They see all stations, all data under this org_id. The Owner dashboard queries `stations WHERE org_id = ?`.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /organizations/` | Owner (during onboarding) |
| READ | `GET /organizations/{id}/` | Owner |
| UPDATE | `PATCH /organizations/{id}/` | Owner |
| DELETE | Not supported (cascading would destroy everything) |

---

## 1.2 `name` (TEXT)

**Why it exists:** Human-readable label for the business entity (e.g., "Sri Venkateswara Fuels Pvt Ltd"). Used in UI headers and reports.

**Cross-table relationships:**
- No direct FK relationships. This is a display-only field.
- Appears in Owner dashboard headers and exported reports.

**Persona interactions:**
- **Sales Boy:** May see it as a branding element in the app header. Never edits it.
- **Station Manager:** May see it in headers. Never edits it.
- **Area Manager:** Sees it as a label when viewing org-level reports.
- **Owner:** Sets it during onboarding, can update it.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | `POST /organizations/` (during creation) | Owner |
| READ | `GET /organizations/{id}/` | Owner, Area Manager |
| UPDATE | `PATCH /organizations/{id}/` | Owner |

---

## 1.3 `created_at` (TIMESTAMPTZ)

**Why it exists:** Audit trail — records when the organization was created. Auto-set by the database.

**Cross-table relationships:**
- No FK relationships. Purely for audit/analytics (e.g., "how long has this business been on the platform").

**Persona interactions:**
- **All personas:** Never interact with this directly. It's metadata for internal analytics.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | Auto-set on INSERT | System |
| READ | `GET /organizations/{id}/` | Owner (optional display) |
| UPDATE | Never modified |

---

# Table 2: `stations`

## 2.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

**Why it exists:** Uniquely identifies a physical petrol pump station. This is the PRIMARY SCOPING KEY for almost all operational data in the system.

**Cross-table relationships:**
- `fuel_types.station_id` → Each station defines its own fuel types with station-specific pricing.
- `tanks.station_id` → Physical underground tanks belong to this station.
- `nozzles.station_id` → Dispensing nozzles belong to this station.
- `lubricant_items.station_id` → Lubricant inventory is per-station.
- `sales_sessions.station_id` → Every shift report is filed against a specific station.
- `dip_readings.station_id` → Tank measurements are station-specific.
- `stock_deliveries.station_id` → Fuel deliveries go to a specific station's tanks.
- `credit_accounts.station_id` → Customer credit accounts are station-local.
- `expenses.station_id` → Expenses are incurred at a specific station.
- `attendance.station_id` → Attendance is tracked per-station.
- `daily_reports.station_id` → The consolidated daily report is per-station.
- `user_roles.station_id` → Staff assignments are per-station (except Owner who has station_id = NULL).

**Persona interactions:**
- **Sales Boy:** Everything they do is scoped to their assigned station_id. They never see data from another station.
- **Station Manager:** Manages exactly one station. All their queries filter by this station_id.
- **Area Manager:** Can view multiple stations. They select a station to drill into.
- **Owner:** Sees all stations. The dashboard lists all stations under their org and aggregates their daily reports.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /stations/` | Owner |
| READ | `GET /stations/{id}/` | All personas with access |
| UPDATE | `PATCH /stations/{id}/` | Owner, Station Manager |
| DELETE | `DELETE /stations/{id}/` | Owner (cascades all data) |

---

## 2.2 `org_id` (UUID, FK → organizations)

**Why it exists:** Links this station to its parent organization. This is the tenant boundary — ensures a station's data is only visible to users in the same org.

**Cross-table relationships:**
- `organizations.id` → Direct parent. Determines which Owner/Area Manager can see this station.
- `user_roles.org_id` → When checking if a user has access to this station, the system verifies that the user's role has the same org_id as the station's org_id.

**Persona interactions:**
- **Sales Boy / Station Manager:** Never see this value. It's implicit in their role assignment.
- **Area Manager:** Used to filter which stations they can access.
- **Owner:** Used to load "My Stations" list on the dashboard.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | `POST /stations/` (during creation) | Owner |
| READ | Included in `GET /stations/{id}/` | Owner, Area Manager |
| UPDATE | Never changes (station can't move between orgs) |

---

## 2.3 `name` (TEXT)

**Why it exists:** Human-readable name of the station (e.g., "Marathahalli HP Pump"). Displayed across all UIs.

**Cross-table relationships:**
- `user_roles.stations.name` → Joined when displaying role selection screen ("Sales Boy at Marathahalli HP Pump").
- Appears in daily report headers, expense reports, and Owner dashboard station cards.

**Persona interactions:**
- **Sales Boy:** Sees it in the app header and role selection.
- **Station Manager:** Sees it in headers. Can update it.
- **Area Manager:** Sees it in station lists.
- **Owner:** Sees it on dashboard cards. Can update it.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | `POST /stations/` | Owner |
| READ | `GET /stations/{id}/` | All |
| UPDATE | `PATCH /stations/{id}/` | Owner, Station Manager |

---

## 2.4 `address` (TEXT, nullable)

**Why it exists:** Physical location of the station. Used for display and potential future geolocation features.

**Cross-table relationships:**
- No FK relationships. Display-only, shown on Owner dashboard station cards.

**Persona interactions:**
- **Sales Boy:** May see it in station info. Never edits.
- **Station Manager:** Can update it.
- **Owner:** Sees it on station cards. Can update it.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | `POST /stations/` | Owner |
| READ | `GET /stations/{id}/` | All |
| UPDATE | `PATCH /stations/{id}/` | Owner, Station Manager |

---

## 2.5 `created_at` (TIMESTAMPTZ)

**Why it exists:** Audit — when the station was added to the system.

**Cross-table relationships:** None. Audit metadata.

**Persona interactions:** Not directly visible to any persona. Internal use.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | Auto on INSERT | System |
| READ | Optional in API response | Owner |

---

# Table 3: `app_users`

## 3.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

**Why it exists:** Uniquely identifies a human user in the system. Linked to Supabase Auth user ID for authentication.

**Cross-table relationships:**
- `user_roles.user_id` → A user can have multiple roles across stations. This FK is how we know what a person is authorized to do.
- `sales_sessions.user_id` → Tracks which Sales Boy submitted each shift report. Critical for accountability.
- `sales_sessions.approved_by` → Tracks which Manager approved a shift report.
- `dip_readings.created_by` → Who took the tank measurement.
- `stock_deliveries.created_by` → Who logged the fuel delivery.
- `credit_transactions.created_by` → Who recorded the credit/repayment.
- `expenses.created_by` → Who logged the expense.
- `expenses.staff_id` → If the expense is a salary payout, which staff it's for.
- `attendance.user_id` → Whose attendance is being marked.
- `attendance.marked_by` → Who marked the attendance (the Manager).
- `daily_reports.submitted_by` → Who finalized the daily report.

**Persona interactions:**
- **Sales Boy:** This is their identity. Their user_id appears on every shift report they submit.
- **Station Manager:** Their user_id appears on approvals, expenses, attendance marks, stock entries.
- **Area Manager / Owner:** Their user_id appears when they perform any write action.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | Auto-created on first OTP verification | System |
| READ | `GET /users/me/` | The user themselves |
| UPDATE | `PATCH /users/me/` (name change) | The user themselves, or Manager editing staff |

---

## 3.2 `phone` (TEXT, UNIQUE)

**Why it exists:** The primary authentication credential. Users log in via phone OTP. The UNIQUE constraint ensures one account per phone number.

**Cross-table relationships:**
- Used during OTP login to find/create the user.
- Displayed to Manager on the staff list (ManagerConfig page) for contact purposes.
- `credit_accounts.phone` → Not directly linked, but conceptually similar (customer phone for credit tracking).

**Persona interactions:**
- **Sales Boy:** Enters their phone to log in. Sees their own phone in profile.
- **Station Manager:** Sees staff phone numbers in the config/staff page. Enters new staff phone when adding a Sales Boy.
- **Owner:** Can see all staff phone numbers.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | Auto on first OTP verification | System |
| READ | `GET /users/me/`, staff listing | Self, Manager, Owner |
| UPDATE | `PATCH /users/{id}/` | Manager (editing staff), Self |

---

## 3.3 `name` (TEXT)

**Why it exists:** Display name for the user (e.g., "Rahul Kumar"). Shown on shift report cards, approval screens, attendance lists.

**Cross-table relationships:**
- Joined via `sales_sessions.user_id → app_users.name` when Manager views pending approvals ("Shift Report by Rahul Kumar").
- Joined via `user_roles → app_users.name` in staff management.
- Joined via `attendance → app_users.name` in attendance marking.

**Persona interactions:**
- **Sales Boy:** Sets their name on first login. Sees it in profile.
- **Station Manager:** Sees staff names on approval cards, attendance, staff list. Can edit staff names.
- **Owner:** Sees names on reports and dashboards.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | During first login / staff creation | User, Manager |
| READ | All list views | All |
| UPDATE | `PATCH /users/{id}/` | Self, Manager, Owner |

---

## 3.4 `created_at` (TIMESTAMPTZ)

**Why it exists:** Audit — when the user account was created.

**Cross-table relationships:** None. Internal audit.

**Persona interactions:** Not visible to end users.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | Auto on INSERT | System |
| READ | Admin only | System |

---

# Table 4: `user_roles`

## 4.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

**Why it exists:** Uniquely identifies a role assignment. A user can have multiple role rows (e.g., Sales Boy at Station A, Manager at Station B).

**Cross-table relationships:**
- Referenced by the frontend to determine which role is "active" (stored in localStorage).
- No other table has a FK to this id directly.

**Persona interactions:**
- **All:** After login, the user sees a role selection screen listing all their `user_roles`. They tap one to set it as active.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /stations/{id}/staff/` | Manager, Owner |
| READ | `GET /users/me/roles/` | Self |
| DELETE | `DELETE /user-roles/{id}/` | Manager, Owner (removing staff) |

---

## 4.2 `user_id` (UUID, FK → app_users)

**Why it exists:** Links this role to the human user. One user → many roles.

**Cross-table relationships:**
- `app_users.id` → The person who holds this role.
- When loading staff for a station, we query `user_roles WHERE station_id = X` and join `app_users` to get names/phones.

**Persona interactions:**
- **Manager:** When adding a Sales Boy, they enter a phone number. The system finds/creates the `app_users` row, then creates a `user_roles` row with that user_id.
- **Owner:** Same capability as Manager.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On role creation | Manager, Owner |
| READ | Joined in staff listings | Manager, Owner |

---

## 4.3 `org_id` (UUID, FK → organizations)

**Why it exists:** Scopes this role to an organization. Ensures a user can only access data within their org's stations.

**Cross-table relationships:**
- `organizations.id` → The business this role belongs to.
- Used in permission checks: `user_has_station_access(station_id)` verifies the user has a role with matching org_id.

**Persona interactions:**
- **All:** Invisible to users. Enforced by the system for data isolation.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | Auto-set from station's org_id on role creation | System |
| READ | Internal only | System |

---

## 4.4 `station_id` (UUID, FK → stations, NULLABLE)

**Why it exists:** Scopes this role to a specific station. NULL means org-wide (used for Owner and Area Manager roles who aren't tied to one station).

**Cross-table relationships:**
- `stations.id` → Which station this person works at.
- When station_id is NULL, the user has org-level access (can see all stations).
- Used to scope all data queries: a Sales Boy with station_id = X only sees data WHERE station_id = X.

**Persona interactions:**
- **Sales Boy:** Always has a non-null station_id. Defines their entire data scope.
- **Station Manager:** Always has a non-null station_id.
- **Area Manager:** May have NULL (sees all stations) or specific station_id.
- **Owner:** Always NULL — sees everything in the org.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On role creation | Manager, Owner |
| READ | Used for data scoping | System |

---

## 4.5 `role` (ENUM: owner, area_manager, station_manager, sales_boy)

**Why it exists:** Defines what this user can DO at the assigned station. The core of the permission system.

**Cross-table relationships:**
- Checked in every API endpoint's permission decorator: `@require_permission("approve_shift_report")` looks up whether this role has that module permission.
- Determines which navigation items appear in the frontend (Sales Boy sees shift report wizard, Manager sees approvals, Owner sees dashboard).

**Persona interactions:**
- **Sales Boy:** Their role restricts them to submitting shift reports and viewing their own submissions.
- **Station Manager:** Gets approval, stock, expense, attendance, credit capabilities.
- **Owner:** Inherits all Manager capabilities plus station/org management.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On role creation | Owner (creates Managers), Manager (creates Sales Boys) |
| READ | `GET /users/me/roles/` | Self |
| UPDATE | Role changes require delete + recreate | Owner |

---

## 4.6 `salary_per_shift` (INTEGER, paise)

**Why it exists:** Tracks how much this staff member earns per shift. Used for salary payout calculations and expense tracking.

**Cross-table relationships:**
- `expenses` → When Manager does a salary payout expense, this value determines the amount.
- Displayed on the Manager's staff management page.

**Persona interactions:**
- **Sales Boy:** Can see their own salary in profile (SalesBoyEarnings page).
- **Station Manager:** Sets and updates this value in staff config.
- **Owner:** Can view and update.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On role creation | Manager, Owner |
| READ | Profile, staff list | Self, Manager, Owner |
| UPDATE | `PATCH /user-roles/{id}/` | Manager, Owner |

---

## 4.7 `created_at` (TIMESTAMPTZ)

**Why it exists:** When this role was assigned. Audit trail.

**Cross-table relationships:** None.

**Persona interactions:** Not visible to end users.

**Operations:** Auto-set on INSERT. Read-only.

---

# Table 5: `fuel_types`

## 5.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

**Why it exists:** Uniquely identifies a fuel product at a station (e.g., "Petrol", "Diesel", "XP95").

**Cross-table relationships:**
- `tanks.fuel_type_id` → Each tank stores exactly one fuel type. Multiple tanks can store the same fuel type.
- `nozzles.fuel_type_id` → Each nozzle dispenses one fuel type (inherited from its tank).
- `stock_deliveries.fuel_type_id` → Fuel deliveries are categorized by fuel type.
- `nozzle_readings` → Indirectly connected via nozzles. The fuel_type determines which nozzle groups to show together in the UI.

**Persona interactions:**
- **Sales Boy:** Sees fuel type names on nozzle reading cards (e.g., "Pump 1, Nozzle 1 — Petrol").
- **Station Manager:** Creates, edits, and deletes fuel types. Updates pricing.
- **Owner:** Can manage fuel types.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /stations/{id}/fuel-types/` | Manager, Owner |
| READ | `GET /stations/{id}/fuel-types/` | All |
| UPDATE | `PATCH /fuel-types/{id}/` | Manager, Owner |
| DELETE | `DELETE /fuel-types/{id}/` | Manager, Owner |

---

## 5.2 `station_id` (UUID, FK → stations)

**Why it exists:** Fuel types are station-specific. Different stations may sell different fuel products at different prices.

**Cross-table relationships:**
- `stations.id` → Parent station.

**Persona interactions:** Invisible. Used for data scoping.

**Operations:** Set on creation. Never changes.

---

## 5.3 `name` (TEXT)

**Why it exists:** Human label (e.g., "Petrol", "Diesel", "XP95 Premium"). Displayed everywhere fuel is referenced.

**Cross-table relationships:**
- Joined via `nozzles → fuel_types.name` on shift report forms.
- Joined via `tanks → fuel_types.name` on stock delivery forms.
- Used in daily report per-fuel volume breakdowns.

**Persona interactions:**
- **Sales Boy:** Sees on nozzle reading cards.
- **Manager:** Edits in fuel type config.
- **Owner:** Sees in daily reports.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On creation | Manager, Owner |
| READ | All views | All |
| UPDATE | `PATCH /fuel-types/{id}/` | Manager, Owner |

---

## 5.4 `current_price` (INTEGER, paise)

**Why it exists:** The current selling price per litre in paise (e.g., 10450 = ₹104.50). Used to calculate the sales amount for nozzle readings.

**Cross-table relationships:**
- `nozzle_readings.fuel_price` → When a shift report is created, the current_price is **snapshotted** into `nozzle_readings.fuel_price`. This means historical reports retain the price at time of sale, even if the price changes later.
- `daily_reports` → Indirectly connected: total_fuel_sales is calculated from nozzle_readings.amount which used this price at snapshot time.

**Persona interactions:**
- **Sales Boy:** Sees the pre-filled price on the Shift Step. Can temporarily override it for their shift (e.g., if price changed mid-day and system hasn't been updated yet).
- **Station Manager:** Updates this value when fuel prices change (via Config page).
- **Owner:** Can update prices.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On creation | Manager, Owner |
| READ | Shift report form, config | All |
| UPDATE | `PATCH /fuel-types/{id}/` | Manager, Owner |

---

## 5.5 `color` (TEXT, nullable)

**Why it exists:** UI accent color for this fuel type (e.g., "#3B82F6" for blue petrol, "#F59E0B" for yellow diesel). Used in charts and nozzle cards.

**Cross-table relationships:** None (display only).

**Persona interactions:**
- **All:** See colored badges/cards. Only Manager/Owner configure it.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET / UPDATE | `PATCH /fuel-types/{id}/` | Manager, Owner |
| READ | UI rendering | All |

---

## 5.6 `created_at` (TIMESTAMPTZ)

Audit. Auto-set. Read-only.

---

# Table 6: `tanks`

## 6.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

**Why it exists:** Uniquely identifies a physical underground storage tank.

**Cross-table relationships:**
- `nozzles.tank_id` → Nozzles draw fuel from this tank. Multiple nozzles can share one tank.
- `dip_readings.tank_id` → Physical dip stick measurements are taken per-tank.
- `stock_deliveries.tank_id` → Fuel deliveries go into a specific tank.

**Persona interactions:**
- **Sales Boy:** Sees tank names when entering dip readings.
- **Manager:** Configures tanks, adds stock deliveries to specific tanks, views dip reading variances.
- **Owner:** Views tank stock levels and variances.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /stations/{id}/tanks/` | Manager, Owner |
| READ | `GET /stations/{id}/tanks/` | All |
| UPDATE | `PATCH /tanks/{id}/` | Manager, Owner |
| DELETE | `DELETE /tanks/{id}/` | Manager, Owner |

---

## 6.2 `station_id` (UUID, FK → stations)

**Why it exists:** Tanks belong to a station.

**Cross-table relationships:** `stations.id` → Parent.

**Operations:** Set on creation. Never changes.

---

## 6.3 `fuel_type_id` (UUID, FK → fuel_types)

**Why it exists:** Defines what fuel this tank stores. A tank can only hold ONE fuel type. This drives the entire fuel-to-nozzle mapping chain: `FuelType → Tank → Nozzle`.

**Cross-table relationships:**
- `fuel_types.id` → What's in this tank.
- `nozzles.fuel_type_id` → When a nozzle is linked to this tank, it inherits the tank's fuel_type_id.
- `stock_deliveries.fuel_type_id` → Redundantly stored on deliveries for easy filtering, but should match tank's fuel_type.

**Persona interactions:**
- **Manager:** Selects fuel type when creating a tank. When adding a nozzle and assigning it to a tank, the nozzle's fuel type auto-updates to match the tank's.
- **Sales Boy:** Indirectly affected — nozzle cards show fuel names derived from this chain.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On tank creation | Manager, Owner |
| READ | UI displays | All |
| UPDATE | Theoretically changeable, but risky (breaks historical data integrity) |

---

## 6.4 `name` (TEXT)

**Why it exists:** Label (e.g., "Tank 1 - Petrol", "UG Tank 2"). Displayed in stock, dip reading, and delivery UIs.

**Cross-table relationships:** Display label joined in dip readings and stock delivery forms.

**Persona / Operations:** Manager creates. All see in UIs.

---

## 6.5 `capacity` (INTEGER, litres)

**Why it exists:** Maximum litres the tank can hold. Used to validate stock deliveries (warn if delivery would exceed capacity) and display fill level.

**Cross-table relationships:**
- `stock_deliveries.volume` → On delivery, `current_stock + volume` should not exceed capacity (validation).
- Displayed on Manager's stock page as "X L / Y L" indicator.

**Persona interactions:**
- **Manager:** Sets on creation. Sees fill level on stock page.
- **Owner:** Sees fill levels.
- **Sales Boy:** Not visible.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On creation | Manager, Owner |
| READ | Stock views | Manager, Owner |
| UPDATE | `PATCH /tanks/{id}/` | Manager, Owner |

---

## 6.6 `current_stock` (INTEGER, litres)

**Why it exists:** Running balance of fuel in the tank. Modified by two operations: stock deliveries (increase) and shift report approvals (decrease by dispensed volume).

**Cross-table relationships:**
- `stock_deliveries.volume` → On fuel delivery: `current_stock += delivery_volume`
- `nozzle_readings.volume` → On shift approval: `current_stock -= SUM(nozzle_reading volumes for nozzles linked to this tank)` (this is currently NOT implemented in the prototype — identified as an improvement)
- `dip_readings.expected_volume` → The dip reading form pre-fills `expected_volume` from `current_stock` for variance calculation.

**Persona interactions:**
- **Sales Boy:** Never directly modifies. Indirectly decreases it when their shift report is approved.
- **Manager:** Increases it by adding stock deliveries. Views it on stock page. Sees dip variance (actual vs expected).
- **Owner:** Views it on station detail.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| INCREMENT | `POST /stock-deliveries/` (triggered) | Manager, Owner |
| DECREMENT | On shift approval (triggered) | System |
| READ | Stock views | Manager, Owner |
| MANUAL SET | Admin override (if physical audit reveals discrepancy) | Owner |

---

## 6.7 `created_at` (TIMESTAMPTZ)

Audit. Auto-set. Read-only.

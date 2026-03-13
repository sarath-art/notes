# PetrolBook — Column Architecture Report (Part 2)

> Continuation: Tables 7–12

---

# Table 7: `nozzles`

## 7.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

**Why it exists:** Uniquely identifies a physical dispensing nozzle on a pump.

**Cross-table relationships:**
- `nozzle_readings.nozzle_id` → Every meter reading in a shift report is linked to a specific nozzle. This is the granular unit of fuel accountability.
- Used to look up `last_closing_reading` when a Sales Boy starts a new shift.

**Persona interactions:**
- **Sales Boy:** Sees nozzle cards on the readings step. Each card shows pump number, nozzle number, fuel type, and pre-filled opening reading.
- **Manager:** Configures nozzles in station setup (assigns nozzles to tanks, adds new nozzles to pumps).
- **Owner:** Can configure nozzles.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /stations/{id}/nozzles/` | Manager, Owner |
| READ | `GET /stations/{id}/nozzles/` | All |
| UPDATE | `PATCH /nozzles/{id}/` | Manager, Owner |
| DELETE | `DELETE /nozzles/{id}/` | Manager, Owner |

---

## 7.2 `station_id` (UUID, FK → stations)

**Why it exists:** Nozzles belong to a station. Used for data scoping — a Sales Boy only sees nozzles for their assigned station.

**Cross-table relationships:** `stations.id` → Parent.

**Operations:** Set on creation. Never changes.

---

## 7.3 `tank_id` (UUID, FK → tanks)

**Why it exists:** Defines which underground tank feeds this nozzle. This is the critical physical link: when fuel is dispensed through this nozzle, the volume should decrement from the linked tank's `current_stock`.

**Cross-table relationships:**
- `tanks.id` → The source tank. One tank can feed multiple nozzles.
- `tanks.fuel_type_id` → The nozzle's fuel type is inherited from this tank. When Manager reassigns a nozzle to a different tank, the nozzle's fuel_type_id must also update.
- `dip_readings.tank_id` → Indirectly connected: dip readings measure what's in the tank, nozzle readings measure what came out. The variance = `dip_volume - (tank.current_stock - SUM(dispensed volumes via nozzles linked to this tank))`.

**Persona interactions:**
- **Sales Boy:** Never sees tank_id directly, but it determines which fuel type label appears on their nozzle cards.
- **Manager:** Configures this in pump setup. Selects which tank a nozzle draws from via a dropdown.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On creation | Manager, Owner |
| READ | Config UI | Manager, Owner |
| UPDATE | `PATCH /nozzles/{id}/` (reassign to different tank) | Manager, Owner |

---

## 7.4 `fuel_type_id` (UUID, FK → fuel_types)

**Why it exists:** Denormalized field inherited from the linked tank's `fuel_type_id`. Exists for query convenience — avoids joining through tanks every time we need to know a nozzle's fuel type.

**Cross-table relationships:**
- `fuel_types.id` → What this nozzle dispenses. Determines the price used in nozzle_readings.
- `nozzle_readings.fuel_price` → When a shift is submitted, `fuel_types.current_price` (looked up via this nozzle's `fuel_type_id`) is snapshotted into the reading.

**Persona interactions:**
- **Sales Boy:** Sees "Petrol" or "Diesel" label on each nozzle card. Driven by this FK.
- **Manager:** Auto-set when assigning a tank to the nozzle. Never manually edited independently.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | Auto-set from tank's fuel_type when nozzle is created/updated | System |
| READ | All nozzle displays | All |
| UPDATE | Auto-updates when tank_id changes | System |

---

## 7.5 `pump_number` (INTEGER)

**Why it exists:** Groups nozzles into physical pumps. There is no separate `pumps` table — a "pump" is a logical grouping of nozzles with the same `pump_number`.

**Cross-table relationships:**
- No direct FKs. Used in UI grouping: "Pump 1" shows all nozzles where pump_number = 1.
- `nozzle_readings` → Indirectly connected. Shift report cards are grouped by pump_number for readability.
- Combined with `nozzle_number` forms a unique identifier within a station (should be UNIQUE(station_id, pump_number, nozzle_number)).

**Persona interactions:**
- **Sales Boy:** Sees "Pump 1 — Nozzle 1" labels on their reading cards.
- **Manager:** Sets pump_number when adding nozzles. Can view pump groupings in config.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On creation | Manager, Owner |
| READ | All nozzle UIs | All |
| UPDATE | `PATCH /nozzles/{id}/` | Manager, Owner |

---

## 7.6 `nozzle_number` (INTEGER)

**Why it exists:** Sequential number within a pump. Combined with pump_number creates a human-readable identifier ("Pump 2, Nozzle 3").

**Cross-table relationships:** Same as pump_number — display grouping, no FKs.

**Persona / Operations:** Same as pump_number.

---

## 7.7 `last_closing_reading` (NUMERIC, default 0)

**Why it exists:** THE most critical operational field in the entire system. This is the "chain anchor" — it stores the meter reading at the end of the last shift. The next shift's opening reading auto-fills from this value.

**Cross-table relationships:**
- `nozzle_readings.closing_reading` → When a shift report is submitted, `last_closing_reading` is updated to match the submitted closing_reading. This creates the unbroken chain: `Shift N closing → Shift N+1 opening`.
- `nozzle_readings.opening_reading` → The next shift's opening_reading is pre-filled from this value via [useStationData.ts](file:///Users/dev/Desktop/station-connect-app/src/hooks/useStationData.ts).
- `daily_reports` → Indirectly: volume = closing - opening for each reading, summed up in daily report totals.

**Persona interactions:**
- **Sales Boy:** Never edits this directly. They see it as their pre-filled opening reading. If it doesn't match the physical meter, they change their opening reading (the system accepts it silently).
- **Manager:** Can see this in config (the current meter state). In the production system, should have a "Force Reset" capability for error correction.
- **Owner:** Can view current readings.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SEED | Manual entry during station onboarding | Manager, Owner |
| AUTO-UPDATE | On shift report submission | System (triggered by Sales Boy submit) |
| READ | Nozzle config, pre-fill for next shift | All |
| FORCE RESET | Admin override (future) | Manager, Owner |

---

## 7.8 `created_at` (TIMESTAMPTZ)

Audit. Auto-set. Read-only.

---

# Table 8: `sales_sessions` (Shift Reports)

## 8.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

**Why it exists:** Uniquely identifies a shift report — the atomic unit of Sales Boy accountability.

**Cross-table relationships:**
- `nozzle_readings.session_id` → All nozzle readings in this shift.
- `lubricant_sales.session_id` → All lube sales in this shift.
- `dip_readings.session_id` → Dip readings optionally linked to this shift.
- `credit_transactions.session_id` → Credit given during this shift.
- `daily_reports` → Aggregated by the nightly cron via `WHERE shift_start::date = report_date AND status = 'approved'`.

**Persona interactions:**
- **Sales Boy:** Creates one per shift. Sees their submission list.
- **Manager:** Reviews, approves, returns, rejects. Sees all pending and approved sessions.
- **Owner:** Sees sessions indirectly through daily report aggregation.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| CREATE | `POST /stations/{id}/shift-reports/` | Sales Boy, Manager, Owner |
| READ | `GET /shift-reports/{id}/` | Submitter, Manager, Owner |
| UPDATE | `PATCH /shift-reports/{id}/` (resubmit) | Sales Boy (only if status = returned) |
| APPROVE | `POST /shift-reports/{id}/approve/` | Manager, Owner |
| RETURN | `POST /shift-reports/{id}/return/` | Manager, Owner |

---

## 8.2 `station_id` (UUID, FK → stations)

**Why it exists:** Scopes this shift report to a station.

**Cross-table relationships:** `stations.id` → Parent station.

**Operations:** Set on creation from the active role's station_id. Never changes.

---

## 8.3 `user_id` (UUID, FK → app_users)

**Why it exists:** Who submitted this shift report. The primary accountability link.

**Cross-table relationships:**
- `app_users.id` → Joined to get the submitter's name on approval cards.
- `attendance.user_id` → Cross-referencing: is this person marked present today?
- `user_roles.user_id` → Validates this person is actually assigned to this station.

**Persona interactions:**
- **Sales Boy:** Auto-set to their user_id. They can only see their own submissions.
- **Manager:** Sees the submitter name on each pending card. Uses it for accountability.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | Auto from auth context | System |
| READ | Approval cards, submission list | Manager, Self |

---

## 8.4 `shift_start` / 8.5 `shift_end` (TIMESTAMPTZ)

**Why they exist:** Define when this shift occurred. Used for: (a) grouping shifts by date for the daily report cron, (b) displaying shift time ranges on approval cards, (c) validating that shifts don't overlap for the same user.

**Cross-table relationships:**
- `daily_reports.report_date` → The cron job uses `shift_start::date` to determine which date this shift belongs to. If shift_start is March 10 at 10 PM and shift_end is March 11 at 6 AM, this shift is counted in March 10's daily report.
- `nozzle_readings.created_at` → Implicitly scoped within this time window.

**Persona interactions:**
- **Sales Boy:** Sets both on the Shift Step (date picker + time picker). Can adjust for overnight shifts.
- **Manager:** Sees on approval cards (e.g., "06:00 – 14:00").

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | On creation | Sales Boy |
| READ | Approval cards | Manager, Owner |
| UPDATE | On resubmit (if returned) | Sales Boy |

---

## 8.6 `status` (ENUM: draft, submitted, returned, approved, rejected)

**Why it exists:** Tracks the lifecycle state of the shift report. Determines what actions are available.

**Cross-table relationships:**
- `daily_reports` → Only sessions with `status = 'approved'` are included in the nightly aggregation.
- `credit_transactions.status` → Credit txns move to 'approved' when the parent session is approved.
- Determines whether `lubricant_items.stock_qty` gets decremented (only on approval).

**Persona interactions:**
- **Sales Boy:** Sees their report status. Can only edit if `returned`.
- **Manager:** Transitions status via approve/return/reject actions.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | `submitted` on creation | System |
| UPDATE to `approved` | `POST /shift-reports/{id}/approve/` | Manager, Owner |
| UPDATE to `returned` | `POST /shift-reports/{id}/return/` | Manager, Owner |
| UPDATE to `submitted` | On resubmit | Sales Boy |

---

## 8.7–8.12 Financial fields: `total_fuel_sales`, `total_lube_sales`, `cash_collected`, `upi_collected`, `card_collected`, `total_loans`

**Why they exist:** Pre-calculated totals stored on the session for fast reads. Avoids re-summing child records every time the approval list loads.

**Cross-table relationships:**
- All are aggregated into `daily_reports` columns of the same names by the nightly cron: `SUM(ss.total_fuel_sales)`, etc.
- `total_fuel_sales` = `SUM(nozzle_readings.amount)` for readings in this session.
- `total_lube_sales` = `SUM(lubricant_sales.quantity × lubricant_sales.price)`.
- `total_loans` = `SUM(credit_transactions.amount)` for credit txns in this session.
- `cash/upi/card_collected` = directly entered by Sales Boy.

**Persona interactions:**
- **Sales Boy:** Enters cash/upi/card. Sees calculated totals on review step.
- **Manager:** Sees totals on approval cards. Quick validation check.
- **Owner:** Sees aggregated totals in daily reports.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET / UPDATE | Calculated on submit/resubmit | System (from child records + Sales Boy input) |
| READ | Approval cards, submission list, daily report | Manager, Sales Boy, Owner |

---

## 8.13 `shortage_amount` (INTEGER, paise)

**Why it exists:** When total_collected < total_expected (fuel + lube sales), the difference is recorded as a shortage. This becomes a staff debt — the Sales Boy owes this amount.

**Cross-table relationships:**
- Appears in Manager Debtors page (staff tab) as "Staff Shortages."
- Manager can collect shortage payments, which decrement this value.

**Persona interactions:**
- **Sales Boy:** Sees their shortage on the review step. Knows they owe the station.
- **Manager:** Sees staff shortages in debtors. Can collect partial payments.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | Calculated on submit | System |
| READ | Debtors page | Manager, Owner |
| DECREMENT | `POST /shift-reports/{id}/collect-shortage/` | Manager, Owner |

---

## 8.14 `rejection_reason` (TEXT, nullable)

**Why it exists:** When Manager returns a report, they must provide a reason. The Sales Boy sees this on the edit screen to understand what to fix.

**Persona interactions:**
- **Manager:** Writes the reason when returning a report.
- **Sales Boy:** Reads it on the edit/resubmit screen.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| SET | `POST /shift-reports/{id}/return/` | Manager |
| READ | Edit screen | Sales Boy |

---

## 8.15 `approved_by` (UUID, FK → app_users) / 8.16 `approved_at` (TIMESTAMPTZ)

**Why they exist:** Audit trail — who approved this report and when.

**Persona interactions:**
- **Manager:** Auto-set from their user_id when they approve.
- **Owner:** Can see who approved what.

---

## 8.17 `created_at` / 8.18 `updated_at` (TIMESTAMPTZ)

Auto-set. `updated_at` uses a trigger to update on every modification.

---

# Table 9: `nozzle_readings`

## 9.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

Unique reading record. One per nozzle per shift.

---

## 9.2 `session_id` (UUID, FK → sales_sessions)

**Why it exists:** Links this reading to its parent shift report. CASCADE DELETE ensures readings are cleaned up if the session is deleted.

**Cross-table relationships:**
- `sales_sessions.id` → Parent. On resubmit, all readings are deleted and re-inserted.
- `daily_reports` → Readings from approved sessions are summed for volume and amount.

---

## 9.3 `nozzle_id` (UUID, FK → nozzles)

**Why it exists:** Which physical nozzle this reading is for. Links to the nozzle's metadata (pump number, fuel type).

**Cross-table relationships:**
- `nozzles.id` → The physical nozzle. Joined to get pump_number, nozzle_number, fuel_types.name for display.
- `nozzles.last_closing_reading` → On submit, closing_reading updates this field on the nozzle.
- `nozzles.tank_id` → Determines which tank's stock should decrease by this reading's volume.

---

## 9.4 `opening_reading` (NUMERIC) / 9.5 `closing_reading` (NUMERIC)

**Why they exist:** The physical meter values read by the Sales Boy at start and end of their shift. The difference is the volume dispensed.

**Cross-table relationships:**
- `nozzles.last_closing_reading` → opening_reading is pre-filled from this. After submit, closing_reading updates this.
- `volume` → Calculated: `closing_reading - opening_reading`.
- `daily_reports.per_nozzle_volumes` (proposed) → Per-nozzle volumes stored for Owner visibility.

**Persona interactions:**
- **Sales Boy:** Opening is pre-filled. They enter closing. This is the core data entry.
- **Manager:** Sees both on approval details to verify.

---

## 9.6 `volume` (NUMERIC, litres)

**Why it exists:** `closing_reading - opening_reading`. Pre-calculated for fast aggregation.

**Cross-table relationships:**
- `amount` → `volume × fuel_price` gives the sales amount.
- `tanks.current_stock` → Volume should decrement tank stock on approval (improvement over prototype).
- `daily_reports.total_fuel_sales` → SUM of all amounts from approved sessions' readings.
- `daily_reports.per_fuel_volumes` (proposed) → Grouped by fuel_type for Owner visibility.

---

## 9.7 `fuel_price` (INTEGER, paise)

**Why it exists:** Snapshot of `fuel_types.current_price` at the time of this shift. Ensures historical accuracy — if fuel price changes next week, old reports still show the correct revenue.

**Cross-table relationships:**
- `fuel_types.current_price` → Source at time of snapshot.
- `amount` → `volume × fuel_price`.

---

## 9.8 `amount` (INTEGER, paise)

**Why it exists:** `volume × fuel_price`. The revenue from this nozzle for this shift.

**Cross-table relationships:**
- `sales_sessions.total_fuel_sales` → SUM of all nozzle amounts in session.
- `daily_reports.total_fuel_sales` → SUM across approved sessions.

---

## 9.9 `bill_photo_url` (TEXT, nullable)

**Why it exists:** Optional photo proof of the nozzle meter. Uploaded to storage.

**Persona interactions:**
- **Sales Boy:** Can optionally take a photo of the meter for proof.
- **Manager:** Can view the photo on the approval detail screen for verification.

---

## 9.10 `created_at` (TIMESTAMPTZ)

Audit. Auto-set.

---

# Table 10: `lubricant_items`

## 10.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

**Why it exists:** Uniquely identifies a lubricant product stocked at a station.

**Cross-table relationships:**
- `lubricant_sales.item_id` → Sales of this item in shift reports.
- `lube_stock_deliveries.item_id` → Stock replenishment records.

---

## 10.2 `station_id` (UUID, FK → stations)

Station-scoped. Different stations may stock different products.

---

## 10.3 `name` (TEXT)

Display label (e.g., "Castrol Activ 4T 1L", "Shell Helix 500ml").

---

## 10.4 `unit` (TEXT, default '1L')

Display unit for the product (e.g., "1L", "500ml", "5L Can"). Not used in calculations — purely for display.

---

## 10.5 `price` (INTEGER, paise)

**Why it exists:** Current selling price per unit. Used to pre-fill price when Sales Boy records a lube sale.

**Cross-table relationships:**
- `lubricant_sales.price` → Snapshotted on shift submission, similar to fuel_price snapshot.

---

## 10.6 `stock_qty` (INTEGER)

**Why it exists:** Running count of units on hand. The key inventory value.

**Cross-table relationships:**
- `lubricant_sales.quantity` → On shift approval: `stock_qty -= SUM(sale quantities)`. This is the automatic deduction.
- `lube_stock_deliveries.quantity` → On stock addition: `stock_qty += delivery quantity`.
- Low-stock alert: UI flags items where `stock_qty <= 5`.

**Persona interactions:**
- **Sales Boy:** Cannot modify stock_qty directly. They report sales in their shift, but deduction happens only on Manager approval.
- **Manager:** Increases stock_qty by adding deliveries. Views current stock. Sees low-stock alerts.
- **Owner:** Views stock levels.

**Operations:**
| Op | Endpoint | Who |
|---|---|---|
| INCREMENT | `POST /lube-deliveries/` | Manager, Owner |
| AUTO-DECREMENT | On shift approval | System |
| READ | Stock page | Manager, Owner |
| MANUAL SET | Admin override | Owner |

---

## 10.7 `created_at` (TIMESTAMPTZ)

Audit.

---

# Table 11: `lubricant_sales`

## 11.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

Unique sale record. One per lube item per shift.

---

## 11.2 `session_id` (UUID, FK → sales_sessions)

Links to parent shift report. CASCADE DELETE.

---

## 11.3 `item_id` (UUID, FK → lubricant_items)

Which product was sold. Joined to get name and unit for display.

---

## 11.4 `quantity` (INTEGER)

Units sold in this shift. On approval, this value is subtracted from `lubricant_items.stock_qty`.

---

## 11.5 `price` (INTEGER, paise)

Snapshot of the item price at time of sale. Ensures historical accuracy.

**Cross-table relationships:**
- `quantity × price` = line total, summed into `sales_sessions.total_lube_sales`.

---

## 11.6 `created_at` (TIMESTAMPTZ)

Audit.

---

# Table 12: `dip_readings`

## 12.1 [id](file:///Users/dev/Desktop/station-connect-app/src/contexts/AuthContext.tsx#53-223) (UUID, PK)

Unique dip reading record.

---

## 12.2 `station_id` (UUID, FK → stations)

Station-scoped.

---

## 12.3 `tank_id` (UUID, FK → tanks)

Which tank was measured. Joined to get tank name and fuel type for display.

**Cross-table relationships:**
- `tanks.current_stock` → `expected_volume` is pre-calculated from this.
- `tanks.fuel_type_id` → Determines which fuel type this reading is for.

---

## 12.4 `session_id` (UUID, FK → sales_sessions, NULLABLE)

**Why it exists:** Nullable FK allows dip readings to be recorded either: (a) as part of a shift report (linked to session), or (b) standalone by a Manager (session_id = NULL).

**Cross-table relationships:**
- When linked to a session, the reading appears in the shift report detail view.
- When NULL, it's a standalone Manager-entered reading (independent of any shift).

**Persona interactions:**
- **Sales Boy:** Records dip as part of their shift report (session_id is set).
- **Manager:** Can record standalone dip readings (session_id = NULL) — future feature.

---

## 12.5 `reading_date` (DATE)

When the physical dip reading was taken.

---

## 12.6 `dip_volume` (INTEGER, litres)

**Why it exists:** The actual physical measurement from the dip stick/rod. This is ground truth.

**Cross-table relationships:**
- `variance` = `dip_volume - expected_volume`. A high variance indicates either a leak, theft, or measurement error.
- Owner dashboard shows variance counts for alerting.

---

## 12.7 `expected_volume` (INTEGER, nullable)

Pre-filled from `tanks.current_stock` at time of reading. Represents what the system thinks should be in the tank.

---

## 12.8 `variance` (INTEGER, nullable)

`dip_volume - expected_volume`. Positive = more fuel than expected. Negative = less (potential loss).

**Cross-table relationships:**
- `Owner Dashboard` → `varianceCount` counts readings where `|variance| > 10`.

---

## 12.9 `note` (TEXT, nullable)

Optional explanation for variance (e.g., "Tanker arrived after stock entry", "Calibration offset").

---

## 12.10 `created_by` (UUID, FK → app_users)

Who recorded this reading. Audit trail.

---

## 12.11 `created_at` (TIMESTAMPTZ)

Audit.

# Station Manager - UI Flows

> **Target Platform:** Mobile App (Android/iOS) - Tablet optimized
> **Design Style:** Professional, data-rich, efficient for daily operations
> **Key Principle:** Each screen description starts with where the user is coming from

---

## Flow 1: Login & Role Selection

### Screen 1.1-1.3: Login Flow
**Same as Sales Boy** - OTP login, stays signed in.

---

### Screen 1.4: Role Selection Screen
**Context:** User logged in or app opened with existing session.

**Visual Layout:**
- Same as Sales Boy role selection
- Shows all roles assigned to this user

**Example Roles for a Station Manager:**
- Card 1: "Station Manager" | "IOCL Petrol - Anna Nagar" | [Select →] (Green accent)
- Card 2: "Sales Boy" | "IOC - T Nagar" | [Select →] (Blue accent)

**User Actions:**
1. User taps "Station Manager" role

**Transitions:**
- On tap → Navigate to Station Manager Home (Screen 2.1)

---

## Flow 2: Station Manager Home Dashboard

### Screen 2.1: Home Dashboard
**Context:** User selected "Station Manager" role. This is the main hub showing station overview and actions.

**Visual Layout:**

**Top Bar:**
- Left: Station name "IOCL Petrol - Anna Nagar"
- Right: Notification bell (shows count) | Profile icon (→ Role Switcher)

**Date Range Selector:**
- "Today ▼" dropdown: Today | Last 7 Days | Last 30 Days | This Month | Custom

---

**Section 1: Fuel Stock Cards (Horizontal Scroll)**

Current fuel stock from last dip reading. Updates when new stock added.

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│   ⛽ Petrol  │  │   🛢️ Diesel  │  │   ⭐ XP95   │  │   📦 View   │
│              │  │              │  │              │  │     All     │
│   4,250 L    │  │   3,800 L    │  │   1,200 L    │  │             │
│   ████████░░ │  │   ███████░░░ │  │   ████░░░░░░ │  │   Lubes →   │
│   42% full   │  │   38% full   │  │   24% full   │  │             │
└──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘
```

- Progress bar shows % of tank capacity
- "View All" card → Shows lubricant stock list

---

**Section 2: Pending Actions Card (Prominent if actions exist)**

```
┌─────────────────────────────────────┐
│ ⚠️ Pending Actions                  │
│                                     │
│ • 3 Sales Reports to approve        │
│ • Dip reading not entered today     │
│ • Attendance not marked             │
│                                     │
│              [Review →]             │
└─────────────────────────────────────┘
```

- Yellow/Orange accent if pending items
- Green with checkmark if all done
- Tap → Goes to Daily Report flow

---

**Section 3: Fuel Sales Graph**

```
┌─────────────────────────────────────┐
│ 📊 Fuel Sales                       │
│                                     │
│     ▂▄▆█▇▅▃▂▄▆█▇▅▃  (Bar chart)    │
│     M T W T F S S                   │
│                                     │
│ ● Petrol  ● Diesel  ● XP95         │
│                                     │
│          [View Details →]           │
└─────────────────────────────────────┘
```

- Stacked or grouped bar chart
- Legend below
- Tap → Detailed sales breakdown

---

**Section 4: Revenue Donut Chart**

```
┌─────────────────────────────────────┐
│ 💰 Revenue Overview                 │
│                                     │
│         ┌─────────────┐             │
│        ╱   ₹8.5L      ╲            │
│       │   Revenue     │            │
│        ╲             ╱             │
│         └─────────────┘             │
│                                     │
│ ● Revenue: ₹8,50,000               │
│ ● Expenses: ₹45,000                │
│ ● Purchases: ₹2,80,000             │
└─────────────────────────────────────┘
```

- Donut with center showing total revenue
- Segments: Revenue (green), Expenses (red), Purchases (blue)
- Tap on segment → See breakdown

---

**Section 5: Stock Updates Summary**

```
┌─────────────────────────────────────┐
│ 🛢️ Stock Updates (This Month)       │
│                                     │
│ Total Loads: 5                      │
│                                     │
│ Petrol:  32,000 L  │  ₹30,88,000   │
│ Diesel:  24,000 L  │  ₹20,88,000   │
│ XP95:     8,000 L  │  ₹8,20,000    │
│                                     │
│          [View History →]           │
└─────────────────────────────────────┘
```

- Shows total number of stock additions
- Volume and amount per fuel type
- Tap → Stock update history

---

**Quick Action Grid (2x3):**

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│ 📝 Daily    │  │ ➕ Add      │  │ 💸 Add      │
│   Report    │  │   Stock     │  │   Expense   │
└─────────────┘  └─────────────┘  └─────────────┘

┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│ 👥 Debtors  │  │ ⚙️ Config   │  │ 👤 Staff    │
│             │  │             │  │             │
└─────────────┘  └─────────────┘  └─────────────┘
```

---

**Bottom Navigation:**
- Home (active) | Reports | Debtors | Config | Profile

---

## Flow 3: Daily Report Workflow

### Screen 3.1: Daily Report Overview
**Context:** User is on Home Dashboard (2.1). User taps "Daily Report" card or "Pending Actions" card. Shows daily report status and workflow.

**Visual Layout:**
- Top Bar: Back arrow (← Home) | Title: "Daily Report"
- Date: "14 December 2024"

**Progress Tracker:**
```
Step 1          Step 2          Step 3
[Approvals] ──→ [Attendance] ──→ [Bank Balance]
    ✓               ●               ○
```

**Step Cards:**

**Card 1: Approve Sales Reports**
```
┌─────────────────────────────────────┐
│ 📋 Sales Reports                    │
│                                     │
│ 3 pending approval                  │
│ 2 approved today                    │
│                                     │
│    Status: ⏳ In Progress           │
│                     [Review →]      │
└─────────────────────────────────────┘
```

**Card 2: Mark Attendance**
```
┌─────────────────────────────────────┐
│ 📅 Attendance                       │
│                                     │
│ Yesterday's attendance              │
│ 0 of 4 staff marked                 │
│                                     │
│    Status: ⏳ Not Started           │
│                      [Mark →]       │
└─────────────────────────────────────┘
```

**Card 3: Bank Balance**
```
┌─────────────────────────────────────┐
│ 🏦 Bank Balance                     │
│                                     │
│ Today's balance not entered         │
│                                     │
│    Status: ⏳ Not Started           │
│                      [Enter →]      │
└─────────────────────────────────────┘
```

**Submit Button (shows when all steps complete):**
- Initially: "Complete all steps to submit" (disabled)
- When ready: "Submit Daily Report" (enabled, primary)

**User Actions:**
1. User taps on any step card to complete that step

**Transitions:**
- On tap "Approve Sales Reports" → Screen 3.2
- On tap "Attendance" → Screen 3.8
- On tap "Bank Balance" → Screen 3.9
- On "Submit Daily Report" → Screen 3.10

---

### Screen 3.2: Sales Reports Approval List
**Context:** User tapped "Approve Sales Reports" from Daily Report Overview (3.1).

**Visual Layout:**
- Top Bar: Back arrow (← Daily Report) | Title: "Approve Reports"

**Tabs:**
- "Pending (3)" | "Approved (2)" | "Rejected (0)"

**Pending Tab (default):**

**Report Card:**
```
┌─────────────────────────────────────┐
│ 👤 Raju Kumar                       │
│ Shift: 6:00 AM - 6:00 PM            │
│ Submitted: 2 hours ago              │
│                                     │
│ Fuel Sales: ₹1,83,730               │
│ Lubes: ₹1,180                       │
│ Loans: 2 customers (₹3,500)         │
│                                     │
│              [Review →]             │
└─────────────────────────────────────┘
```

**User Actions:**
1. User taps "Review" on a report

**Transitions:**
- On tap "Review" → Screen 3.3 (Report Review Detail)

---

### Screen 3.3: Review Sales Report Detail
**Context:** User tapped "Review" on a sales report from approval list (3.2).

**Visual Layout:**
- Top Bar: Back arrow (← Approval List) | Title: "Review Report"

**Sales Boy Info:**
- Avatar, Name: "Raju Kumar"
- Shift: 14 Dec 2024, 6:00 AM - 6:00 PM
- Submitted: 14 Dec 2024, 6:30 PM

**Section 1: Shift Details**
- Fuel Prices: Petrol ₹96.50, Diesel ₹87.00, XP95 ₹102.50

**Section 2: Nozzle Readings (Collapsible)**
```
| Nozzle | Fuel   | Opening | Closing | Volume | Amount   |
|--------|--------|---------|---------|--------|----------|
| 1      | Petrol | 45,230  | 45,780  | 550 L  | ₹53,075  |
| 2      | Petrol | 32,100  | 32,450  | 350 L  | ₹33,775  |
| 3      | Diesel | 28,500  | 29,000  | 500 L  | ₹43,500  |
| 4      | Diesel | 15,200  | 15,800  | 600 L  | ₹52,200  |
```
- **Total Fuel Sales: ₹1,82,550**

**Section 3: Lubricant Sales (Collapsible)**
- Castrol Activ 1L × 2 = ₹900
- Shell Advance 500ml × 1 = ₹280
- **Total Lubricants: ₹1,180**

**Section 4: Dip Readings (Collapsible)**
- Tank 1 (Petrol): 6,980 L (Variance: -70L ⚠️)
- Tank 2 (Diesel): 4,100 L (Variance: +3L ✓)
- Note: "Sales boy note about variance..."

**Section 5: Payment Breakdown**
- Cash: ₹1,50,000
- UPI: ₹30,000
- Card: ₹5,000

**Section 6: Loans Given (Requires Individual Approval)**
```
┌─────────────────────────────────────┐
│ Suresh Kumar                        │
│ TN 01 CD 5678                       │
│ Amount: ₹2,000                      │
│                                     │
│       [❌ Reject]    [✓ Approve]   │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Raju Kumar (Self)                   │
│ Missing from shift - 14 Dec         │
│ Amount: ₹1,730                      │
│                                     │
│       [❌ Reject]    [✓ Approve]   │
└─────────────────────────────────────┘
```

**Loan Approval States:**
- Not reviewed: Shows both buttons
- Approved: Green checkmark, "Approved" label
- Rejected: Red X, "Rejected" label

**Summary Section:**
```
┌─────────────────────────────────────┐
│ Total Sales:        ₹1,83,730      │
│ Total Collected:    ₹1,85,000      │
│ Loans:              ₹3,730         │
│ Status:             ✓ Balanced     │
│                                     │
│ Loans: 2 pending approval           │
└─────────────────────────────────────┘
```

**Action Buttons (sticky at bottom):**
- "Reject Report" (secondary, left) → Opens reject reason modal
- "Approve Report" (primary, right) → Only enabled when all loans reviewed

**User Actions:**
1. User reviews nozzle readings, lubes, payments
2. User approves or rejects each loan individually
3. User taps "Approve Report" or "Reject Report"

**Transitions:**
- On "Reject Report" → Screen 3.4 (Reject Modal)
- On "Approve Report" → Screen 3.5 (Approval Confirmation)
- On Back → Return to Approval List

---

### Screen 3.4: Reject Report Modal
**Context:** User tapped "Reject Report" on report review (3.3).

**Visual Layout (Bottom Sheet):**
- Title: "Reject Report"
- Subtitle: "This will be sent back to Raju Kumar for correction"

**Form:**
- Label: "Reason for rejection"
- Text area (required)
- Placeholder: "e.g., Loan to Suresh not approved, please re-verify"

**Quick Reasons (Chips):**
- "Incorrect readings"
- "Unapproved loan"
- "Payment mismatch"
- "Other"

**Button:**
- "Reject & Send Back" (red/warning color)

**Transitions:**
- On submit → Return to Approval List, report moved to "Rejected" tab

---

### Screen 3.5: Report Approved Confirmation
**Context:** User tapped "Approve Report" after reviewing all loans.

**Visual Layout:**
- Green checkmark animation
- Title: "Report Approved!"
- Details: "Raju Kumar - 14 Dec 2024"
- Approved loans added to debtors

**Button:**
- "Review Next" (if more pending) OR "Done" → Return to Approval List

---

### Screen 3.8: Mark Attendance
**Context:** User tapped "Mark Attendance" from Daily Report Overview (3.1).

**Visual Layout:**
- Top Bar: Back arrow (← Daily Report) | Title: "Mark Attendance"
- Date: "13 December 2024 (Yesterday)"

**Staff List:**

```
┌─────────────────────────────────────┐
│ 👤 Raju Kumar                       │
│ Sales Boy                           │
│                                     │
│  [Present]  [Half Day]  [Absent]   │
│      ●          ○           ○       │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ 👤 Suresh M                         │
│ Sales Boy                           │
│                                     │
│  [Present]  [Half Day]  [Absent]   │
│      ○          ●           ○       │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ 👤 Karthik R                        │
│ Sales Boy                           │
│                                     │
│  [Present]  [Half Day]  [Absent]   │
│      ○          ○           ●       │
└─────────────────────────────────────┘
```

**Selection States:**
- Present: Green filled
- Half Day: Yellow filled
- Absent: Grey filled

**Button:**
- "Save Attendance"

**Transitions:**
- On save → Return to Daily Report Overview, step marked complete

---

### Screen 3.9: Enter Bank Balance
**Context:** User tapped "Bank Balance" from Daily Report Overview (3.1).

**Visual Layout:**
- Top Bar: Back arrow (← Daily Report) | Title: "Bank Balance"
- Date: "14 December 2024"

**Form:**
```
┌─────────────────────────────────────┐
│ Yesterday's Balance: ₹4,50,000     │
│                                     │
│ Today's Bank Balance:               │
│ ┌────────────────────────────┐      │
│ │  ₹                         │      │
│ └────────────────────────────┘      │
│                                     │
│ Note (optional):                    │
│ ┌────────────────────────────┐      │
│ │                            │      │
│ └────────────────────────────┘      │
│                                     │
│            [Save]                   │
└─────────────────────────────────────┘
```

**Transitions:**
- On save → Return to Daily Report Overview, step marked complete

---

### Screen 3.10: Submit Daily Report
**Context:** All steps complete. User tapped "Submit Daily Report" from Overview.

**Visual Layout:**
- Green checkmark animation
- Title: "Daily Report Submitted!"
- Date: 14 December 2024

**Summary:**
- Reports Approved: 5
- Dip Readings: 3 tanks
- Attendance: 4 staff marked
- Bank Balance: ₹5,20,000

**Button:**
- "Go to Home"

---

## Flow 4: Add Stock

### Screen 4.1: Add Stock
**Context:** User tapped "Add Stock" from Home Dashboard quick actions.

**Visual Layout:**
- Top Bar: Back arrow (← Home) | Title: "Add Stock"

**Fuel Selection:**
- Radio buttons: Petrol | Diesel | XP95

**Form (appears after fuel selected):**

```
┌─────────────────────────────────────┐
│ Selected: Petrol                    │
│                                     │
│ Volume Received (Litres):           │
│ ┌────────────────────────────┐      │
│ │  12000                     │      │
│ └────────────────────────────┘      │
│                                     │
│ Amount Paid (₹):                    │
│ ┌────────────────────────────┐      │
│ │  1158000                   │      │
│ └────────────────────────────┘      │
│                                     │
│ Invoice/Challan Number:             │
│ ┌────────────────────────────┐      │
│ │  INV-2024-12345            │      │
│ └────────────────────────────┘      │
│                                     │
│ Supplier (optional):                │
│ ┌────────────────────────────┐      │
│ │  IOCL Depot                │      │
│ └────────────────────────────┘      │
│                                     │
│ Date: 14 Dec 2024 (Today)           │
│                                     │
│       [Add Stock]                   │
└─────────────────────────────────────┘
```

**Note:** Amount categorized as "Purchase" in system

**Transitions:**
- On submit → Success message, return to Home
- Stock meter updates automatically

---

### Screen 4.2: Add Lubricant Stock
**Context:** User tapped "View All" on fuel stock cards, then "Add Lubricant Stock".

**Visual Layout:**
- Top Bar: Back arrow | Title: "Add Lubricant Stock"

**Form:**
- Product dropdown: List of configured lubricants
- Quantity: Number input
- Amount Paid: Currency input
- Invoice Number: Text

**Button:**
- "Add Stock"

---

## Flow 5: Add Expense

### Screen 5.1: Add Expense
**Context:** User tapped "Add Expense" from Home Dashboard.

**Visual Layout:**
- Top Bar: Back arrow (← Home) | Title: "Add Expense"

**Category Selection (Chips or Dropdown):**
- Salary Payout
- Electricity Bill
- Maintenance
- Supplies
- Other

**Form:**
```
┌─────────────────────────────────────┐
│ Category: Electricity Bill          │
│                                     │
│ Description:                        │
│ ┌────────────────────────────┐      │
│ │  December electricity      │      │
│ └────────────────────────────┘      │
│                                     │
│ Amount (₹):                         │
│ ┌────────────────────────────┐      │
│ │  12500                     │      │
│ └────────────────────────────┘      │
│                                     │
│ Payment Mode:                       │
│ ○ Cash  ○ Bank Transfer  ○ UPI     │
│                                     │
│ Date: 14 Dec 2024                   │
│                                     │
│ Attach Receipt (optional):          │
│       [📷 Add Photo]                │
│                                     │
│       [Add Expense]                 │
└─────────────────────────────────────┘
```

**Salary Payout specific fields (if category = Salary):**
- Staff member dropdown
- Shows calculated: Shifts worked, Rate, Gross, Deductions, Net

---

## Flow 6: Debtors Management

### Screen 6.1: Debtors Overview
**Context:** User tapped "Debtors" from Home Dashboard or bottom nav.

**Visual Layout:**
- Top Bar: Title: "Debtors"

**Tabs:**
- "Staff" | "Customers"

---

**Staff Tab:**

```
┌─────────────────────────────────────┐
│ 👤 Raju Kumar                       │
│ Outstanding: ₹1,730                 │
│ Since: 14 Dec 2024                  │
│                          [View →]   │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ 👤 Suresh M                         │
│ Outstanding: ₹500                   │
│ Since: 10 Dec 2024                  │
│                          [View →]   │
└─────────────────────────────────────┘
```

---

**Customers Tab:**

```
┌─────────────────────────────────────┐
│ 👤 Suresh Kumar                     │
│ TN 01 CD 5678                       │
│ Outstanding: ₹5,500                 │
│ Last credit: 14 Dec 2024            │
│                          [View →]   │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ 👤 Ramesh Transport                 │
│ TN 02 XY 1234                       │
│ Outstanding: ₹12,000                │
│ Last credit: 12 Dec 2024            │
│                          [View →]   │
└─────────────────────────────────────┘

         [+ Add New Customer]
```

**User Actions:**
1. Tap on debtor → View detail
2. Tap "+ Add New Customer" → Add customer with loan

---

### Screen 6.2: Staff Debtor Detail
**Context:** User tapped on a staff member from Debtors Staff tab.

**Visual Layout:**
- Top Bar: Back arrow | Title: "Raju Kumar"

**Outstanding Summary:**
- Total Outstanding: ₹1,730

**Transaction History:**
```
┌─────────────────────────────────────┐
│ 14 Dec 2024                         │
│ Missing from shift                  │
│ Amount: ₹1,730                      │
│ Status: ⏳ Pending                  │
│                                     │
│       [Mark as Repaid]              │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ 10 Dec 2024                         │
│ Cash handling error                 │
│ Amount: ₹500                        │
│ Status: ✓ Repaid on 12 Dec          │
└─────────────────────────────────────┘
```

**User Actions:**
1. Tap "Mark as Repaid" → Opens repayment modal

---

### Screen 6.3: Customer Debtor Detail
**Context:** User tapped on a customer from Debtors Customers tab.

**Visual Layout:**
- Top Bar: Back arrow | Title: "Suresh Kumar"

**Customer Info:**
- Phone: +91 98xxx xxxxx
- Vehicle: TN 01 CD 5678

**Outstanding: ₹5,500**

**Transaction History:**
```
┌─────────────────────────────────────┐
│ 14 Dec 2024 - Credit                │
│ Amount: ₹2,000                      │
│ Status: ⏳ Outstanding              │
│ Expected repayment: 20 Dec 2024     │
│                                     │
│       [Mark as Repaid]              │
└─────────────────────────────────────┘
```

**Add Transaction:**
- "+ Add New Loan" button
- "+ Record Repayment" button

---

### Screen 6.4: Mark Repayment Modal
**Context:** User tapped "Mark as Repaid" on any debtor entry.

**Visual Layout (Bottom Sheet):**
- Title: "Record Repayment"

**Form:**
- Amount: Pre-filled with outstanding (editable for partial)
- Repayment Date: Date picker
- Payment Mode: Cash | UPI | Bank
- Comment (optional)

**Button:**
- "Record Repayment"

---

### Screen 6.5: Add New Customer with Loan
**Context:** User tapped "+ Add New Customer" from Customers tab.

**Visual Layout:**
- Top Bar: Back arrow | Title: "Add Customer"

**Form:**
- Name (required)
- Phone (optional)
- Vehicle Number (optional)
- Loan Amount
- Expected Repayment Date
- Comment

**Button:**
- "Add Customer"

---

## Flow 7: Configuration

### Screen 7.1: Configuration Menu
**Context:** User tapped "Config" from Home Dashboard or bottom nav.

**Visual Layout:**
- Top Bar: Title: "Configuration"

**Options List:**
- "Pump & Nozzle Setup" → Configure nozzle fuel types
- "Staff Management" → Add/manage sales boys
- "Fuel Types" → Manage fuel types and prices
- "Lubricant Catalog" → Manage lubricant products

---

### Screen 7.2: Pump & Nozzle Setup
**Context:** User tapped "Pump & Nozzle Setup" from Config menu.

**Visual Layout:**
- Top Bar: Back arrow | Title: "Pump & Nozzle Setup"

**Pump Cards:**

```
┌─────────────────────────────────────┐
│ Pump 1                              │
│                                     │
│ Nozzle 1: Petrol ▼                  │
│ Nozzle 2: Diesel ▼                  │
│                                     │
│         [+ Add Nozzle]              │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Pump 2                              │
│                                     │
│ Nozzle 3: XP95 ▼                    │
│ Nozzle 4: Petrol ▼                  │
│                                     │
│         [+ Add Nozzle]              │
└─────────────────────────────────────┘

         [+ Add Pump]
```

**Fuel Type Dropdown for each nozzle:**
- Petrol, Diesel, XP95 (from configured fuel types)

**Button:**
- "Save Configuration"

---

### Screen 7.3: Staff Management
**Context:** User tapped "Staff Management" from Config menu.

**Visual Layout:**
- Top Bar: Back arrow | Title: "Staff Management"

**Staff List:**

```
┌─────────────────────────────────────┐
│ 👤 Raju Kumar                       │
│ Sales Boy                           │
│ Salary: ₹600/shift                  │
│                          [Edit →]   │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ 👤 Suresh M                         │
│ Sales Boy                           │
│ Salary: ₹600/shift                  │
│                          [Edit →]   │
└─────────────────────────────────────┘

         [+ Add Staff]
```

---

### Screen 7.4: Add/Edit Staff
**Context:** User tapped "+ Add Staff" or "Edit" on a staff member.

**Visual Layout:**
- Top Bar: Back arrow | Title: "Add Staff" or "Edit Staff"

**Form:**
- Name (required)
- Phone Number (required) - will be used for their login
- Role: Sales Boy (only option for now)
- Salary per Shift (₹)

**Button:**
- "Save" or "Add Staff"

---

## Flow 8: View Reports

### Screen 8.1: Reports List
**Context:** User tapped "Reports" in bottom nav.

**Visual Layout:**
- Top Bar: Title: "Reports"
- Month selector: "< December 2024 >"

**Report Cards (by date):**

```
┌─────────────────────────────────────┐
│ 14 Dec 2024                         │
│ Fuel Sales: ₹3,85,000               │
│ Expenses: ₹15,000                   │
│ Status: ✓ Submitted                 │
│                          [View →]   │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ 13 Dec 2024                         │
│ Fuel Sales: ₹4,12,000               │
│ Expenses: ₹8,500                    │
│ Status: ✓ Submitted                 │
│                          [View →]   │
└─────────────────────────────────────┘
```

**User Actions:**
1. Tap on report → View full report detail

---

### Screen 8.2: Report Detail
**Context:** User tapped on a day's report.

**Visual Layout:**
- Same format as Owner's per-station-day report
- Shows: Sales by fuel, Lube sales, Payments, Dip readings, Variances, Expenses, Loans, Bank balance, Attendance

---

## Navigation Summary

```
App Open → Role Selection → Select Station Manager → Home Dashboard (2.1)

Home Dashboard (2.1)
    │
    ├── Pending Actions / Daily Report → Daily Report Overview (3.1)
    │       ├── Approve Reports → Approval List (3.2) → Review Detail (3.3)
    │       ├── Dip Readings → Dip Entry (3.6)
    │       ├── Attendance → Mark Attendance (3.8)
    │       └── Bank Balance → Enter Balance (3.9)
    │
    ├── Add Stock → Add Stock (4.1)
    │
    ├── Add Expense → Add Expense (5.1)
    │
    ├── Debtors → Debtors Overview (6.1)
    │       ├── Staff → Staff Detail (6.2) → Mark Repaid
    │       └── Customers → Customer Detail (6.3) → Mark Repaid / Add Loan
    │
    └── Config → Config Menu (7.1)
            ├── Pump Setup (7.2)
            ├── Staff Management (7.3)
            └── Fuel Types / Lubes

Bottom Navigation:
├── Home (2.1)
├── Reports (8.1)
├── Debtors (6.1)
├── Config (7.1)
└── Profile → Role Switcher
```

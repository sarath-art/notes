# Owner - UI Flows

> **Target Platform:** Mobile App (Android/iOS) - Works on tablet/desktop too
> **Design Style:** Executive dashboard, data visualization focused, clean analytics
> **Key Principle:** The Owner has FULL administrative access and can perform any action a Station Manager can do, but at an organizational scale.

---

## Flow 1: Login

### Screen 1.1: Login Screen
**Same as other roles - OTP based authentication**

---

## Flow 2: Home / Dashboard

### Screen 2.1: Dashboard Home
**Purpose:** High-level overview of all stations performance

**Visual Layout:**
- Top bar: "PetrolBook" logo, notification bell, profile icon
- Welcome: "Hello, [Owner Name]"
- Date range selector: "Last 7 Days ▼" (dropdown: Today, Last 7 Days, Last 30 Days, This Month, Custom)

**Station Selector (if multi-station):**
- Horizontal pill buttons: "All Stations" | "Station 1" | "Station 2" | "Station 3"
- Selected state highlighted

---

**Section 1: Key Metrics Row (horizontal scroll cards)**

**Card 1: Total Revenue**
- Big number: "₹24,56,780"
- Trend: "↑ 12% vs last period" (green) or "↓ 5%" (red)
- Icon: Rupee sign

**Card 2: Total Expenses**
- Big number: "₹3,45,000"
- Trend indicator
- Icon: Expense icon

**Card 3: Net Profit**
- Big number: "₹21,11,780"
- Percentage: "86% margin"
- Icon: Chart up

**Card 4: Credit Outstanding**
- Big number: "₹1,25,000"
- Subtext: "23 customers"
- Icon: Credit card

**Card 5: Variance Alerts**
- Big number: "3"
- Subtext: "tanks flagged"
- Icon: Warning (red if > 0)

---

**Section 2: Fuel Sales Chart**

**Chart Type:** Stacked bar chart or line chart

**Visual:**
- X-axis: Days/Dates in selected range
- Y-axis: Volume in Litres or Amount in ₹
- Toggle: "Volume" | "Revenue" (switch view)
- Legend: Petrol (blue), Diesel (green), Premium (orange)

**Interaction:**
- Tap on bar → Shows tooltip with exact values
- "View Details" link → Navigate to detailed sales breakdown

---

**Section 3: Revenue vs Expenses Donut**

**Chart Type:** Donut/Pie chart

**Segments:**
- Fuel Sales (largest, blue)
- Lubricant Sales (small, purple)
- Expenses (red)
- Center text: "Profit: ₹21,11,780"

**Legend below:**
- Fuel Sales: ₹23,50,000
- Lube Sales: ₹1,06,780
- Expenses: -₹3,45,000
- Net Profit: ₹21,11,780

---

**Section 4: Quick Insights (Cards Row)**

**Card: Attendance**
- Icon: Calendar
- "45 shifts worked"
- "by 5 staff members"
- Tap → Navigate to attendance overview

**Card: Credits**
- Icon: People
- "₹1,25,000 outstanding"
- "₹15,000 overdue"
- Tap → Navigate to credits

**Card: Shortages**
- Icon: Alert
- "₹2,340 total"
- "3 incidents"
- Tap → Navigate to shortages detail

---

**Section 5: Station Performance (if multi-station)**

**List of Station Cards:**

**Card format:**
- Station name: "HP Petrol - Anna Nagar"
- Today's sales: "₹85,000"
- Status indicators:
  - Green dot: "All reports submitted"
  - Yellow dot: "1 pending approval"
  - Red dot: "Variance flagged"
- Tap → Navigate to station detail

---

**Bottom Navigation:**
- Dashboard (active, home icon)
- Stations
- Reports
- Credits
- Profile

---

## Flow 3: Station Detail View

### Screen 3.1: Station Overview
**Purpose:** Detailed view of single station performance

**Visual Layout:**
- Top bar: Back arrow, Station name: "HP Petrol - Anna Nagar"
- Date range selector (same as dashboard)

**Key Metrics Cards (same format as dashboard but for this station):**
- Revenue, Expenses, Profit, Credits, Variances

**Fuel Sales Chart (station specific)**

**Revenue Donut (station specific)**

**Staff Section:**
- List of staff with shifts worked
- Tap → View individual attendance

**Recent Reports:**
- Last 5 daily reports submitted
- Tap → View report detail

---

### Screen 3.2: Daily Report View
**Purpose:** View submitted daily report for a specific date

**Visual Layout:**
- Top bar: Back arrow, Title: "Report - 9 Dec 2024"
- Station: "HP Petrol - Anna Nagar"
- Submitted by: "Rajesh (Station Manager)" at 7:30 PM

---

**Section: Fuel Sales**
- Table format:
  | Fuel Type | Volume | Rate | Amount |
  |-----------|--------|------|--------|
  | Petrol    | 2,450 L | ₹96.50 | ₹2,36,425 |
  | Diesel    | 1,800 L | ₹87.00 | ₹1,56,600 |
  | **Total** | 4,250 L | - | **₹3,93,025** |

---

**Section: Payment Collection**
- Cash: ₹2,80,000
- UPI: ₹85,000
- Card: ₹25,000
- Credit Given: ₹12,525
- Total: ₹4,02,525

---

**Section: Stock Status**
- Table:
  | Tank | Fuel | Closing Stock | Variance |
  |------|------|---------------|----------|
  | Tank 1 | Petrol | 6,250 L | -50 L ⚠️ |
  | Tank 2 | Diesel | 4,100 L | +3 L ✓ |
  | Tank 3 | Petrol | 5,800 L | -2 L ✓ |

---

**Section: Lubricant Sales**
- Total: ₹4,500
- Items sold (expandable list)

---

**Section: Expenses**
- Maintenance: ₹2,000
- Other: ₹500
- Total: ₹2,500

---

**Section: Shortages**
- Raju Kumar: ₹75 (Nozzle 1)
- Suresh M: ₹150 (Nozzle 3)
- Total: ₹225

---

**Section: Credits Given Today**
- Suresh (TN 01 CD 5678): ₹1,000
- Ramesh (TN 02 XY 1234): ₹500
- Total: ₹1,500

---

**Section: Bank Balance**
- Recorded: ₹4,50,000

---

**Section: Attendance**
- Present: Raju, Suresh, Karthik (3)
- Half: None
- Absent: Mohan (1)

---

## Flow 4: Credits / Loans Overview

### Screen 4.1: Credits Dashboard
**Purpose:** View all customer credit across stations

**Visual Layout:**
- Top bar: Back arrow, Title: "Customer Credits"
- Station filter: "All Stations" dropdown

**Summary Cards:**
- Total Outstanding: ₹1,25,000
- Overdue (>30 days): ₹15,000 (red)
- Collected This Month: ₹45,000

**Customer List (sorted by outstanding amount):**

**Card format:**
- Customer name: "Suresh Kumar"
- Vehicle: "TN 01 CD 5678"
- Outstanding: "₹12,500"
- Last credit: "9 Dec 2024"
- Station: "Anna Nagar"
- Overdue badge (if applicable)

**Search bar at top**

**Tap on customer → View ledger (read-only)**

---

### Screen 4.2: Customer Ledger (Read-Only)
**Purpose:** View customer transaction history

**Visual Layout:**
- Top bar: Back arrow, Title: "Suresh Kumar"
- Outstanding balance: "₹12,500"

**Customer Info Card:**
- Phone: +91 98xxx xxxxx
- Vehicle: TN 01 CD 5678
- Station: Anna Nagar

**Transaction List:**
- Row: "9 Dec | Credit | ₹1,000" (red)
- Row: "5 Dec | Credit | ₹2,500" (red)
- Row: "1 Dec | Repayment | -₹500" (green)
- Row: "28 Nov | Credit | ₹3,000" (red)
- ... (scrollable)

**Note: No action buttons - read only for owner**

---

## Flow 5: Attendance Overview

### Screen 5.1: Attendance Dashboard
**Purpose:** View attendance across all stations

**Visual Layout:**
- Top bar: Back arrow, Title: "Attendance"
- Month selector: "< December 2024 >"
- Station filter: "All Stations" dropdown

**Summary Cards:**
- Total Shifts: 156
- Present: 142
- Half: 8
- Absent: 6

**Staff List:**

**Card format:**
- Name: "Raju Kumar"
- Role: "Sales Boy"
- Station: "Anna Nagar"
- Shifts: "22 worked / 26 possible"
- Progress bar: 85% attendance

**Tap on staff → View calendar**

---

### Screen 5.2: Staff Attendance Calendar (Read-Only)
**Purpose:** View individual staff attendance

**Visual Layout:**
- Top bar: Back arrow, Title: "Raju Kumar"
- Station: Anna Nagar
- Role: Sales Boy

**Monthly Calendar Grid:**
- Days color-coded:
  - Green: Present
  - Yellow: Half shift
  - Red: Absent
  - Grey: Future/No data

**Summary:**
- Present: 22 days
- Half: 2 days
- Absent: 4 days

**Salary Info (read-only):**
- Per shift: ₹600
- Gross: ₹13,200
- Deductions: ₹1,575
- Net: ₹11,625

---

## Flow 6: Expenses Overview

### Screen 6.1: Expenses Dashboard
**Purpose:** View expenses across all stations

**Visual Layout:**
- Top bar: Back arrow, Title: "Expenses"
- Date range: "This Month ▼"
- Station filter: "All Stations" dropdown

**Total Expenses Card:**
- Big number: "₹3,45,000"
- Vs last month: "↑ 5%"

**Category Breakdown (Horizontal Bar Chart or Donut):**
- Salaries: ₹1,50,000 (43%)
- Electricity: ₹80,000 (23%)
- Maintenance: ₹65,000 (19%)
- Supplies: ₹30,000 (9%)
- Other: ₹20,000 (6%)

**Expense List (recent):**
- Row: "9 Dec | Electricity | Anna Nagar | ₹12,500"
- Row: "8 Dec | Maintenance | T Nagar | ₹5,000"
- ... (scrollable)

**Tap on expense → View detail**

---

## Flow 7: Exports

### Screen 7.1: Export Reports
**Purpose:** Generate and download CSV reports

**Visual Layout:**
- Top bar: Back arrow, Title: "Export Reports"

**Export Options:**

**Card 1: Sales Report**
- Description: "Daily sales, fuel volumes, revenue"
- Date range picker
- Station selector
- "Generate CSV" button

**Card 2: Expense Report**
- Description: "All expenses by category"
- Date range picker
- Station selector
- "Generate CSV" button

**Card 3: Credit Report**
- Description: "Customer credits and repayments"
- Date range picker
- Station selector
- "Generate CSV" button

**Card 4: Attendance Report**
- Description: "Staff attendance and payroll"
- Date range picker
- Station selector
- "Generate CSV" button

**On Generate:**
- Show loading spinner
- On complete: "Download" button appears or share sheet opens

---

## Flow 8: Station Management

### Screen 8.1: Manage Stations
**Purpose:** Add/edit stations and assign managers

**Visual Layout:**
- Top bar: Back arrow, Title: "Manage Stations"
- FAB: "+ Add Station"

**Station Cards:**

**Card format:**
- Station name: "HP Petrol - Anna Nagar"
- Address: "123 Anna Nagar Main Road"
- Manager: "Rajesh Kumar"
- Staff: "4 sales boys"
- "Edit" button

---

### Screen 8.2: Add/Edit Station
**Purpose:** Create or edit station details

**Visual Layout:**
- Top bar: Back arrow, Title: "Add Station" or "Edit Station"

**Form:**

**Station Name**
- Text input
- Placeholder: "e.g., HP Petrol - Anna Nagar"

**Address**
- Text area
- Placeholder: "Full address"

**Assign Manager**
- Dropdown: List of unassigned managers
- Or "+ Invite New Manager"

**Button:**
- "Save Station" (primary)

---

### Screen 8.3: Invite User
**Purpose:** Invite new manager or area manager

**Visual Layout:**
- Top bar: Back arrow, Title: "Invite User"

**Form:**

**Name**
- Text input

**Phone Number**
- Phone input with +91

**Role**
- Radio: "Station Manager" | "Area Manager"

**Assign to Station (if Station Manager)**
- Dropdown: List of stations

**Assign Stations (if Area Manager)**
- Multi-select: List of stations

**Button:**
- "Send Invite" (primary)

**Note:**
- "User will receive an SMS with login instructions"

---

## Flow 9: Profile & Settings

### Screen 9.1: Profile
**Purpose:** View profile and app settings

**Visual Layout:**
- Profile avatar
- Name: "Venkat Raman"
- Phone: "+91 98765 43210"
- Role: "Owner"
- Organization: "VR Petrol Enterprises"

**Options List:**
- "Organization Settings" → Org name, details
- "Notification Preferences" → Toggle notifications
- "Change Language" → Language picker
- "Help & Support" → Contact info
- "Logout" → Confirmation

---

## Navigation Summary

```
Bottom Nav:
├── Dashboard (Flow 2)
│   ├── Station Cards → Station Detail (Flow 3)
│   ├── Fuel Chart → Sales Detail
│   └── Quick Insights → Respective Flows
├── Stations
│   ├── Station List → Station Detail (Flow 3)
│   └── Daily Reports → Report View (Flow 3.2)
├── Reports
│   ├── Daily Reports History
│   └── Exports (Flow 7)
├── Credits (Flow 4)
└── Profile (Flow 9)
    └── Manage Stations (Flow 8)
```

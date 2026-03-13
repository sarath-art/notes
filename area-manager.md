# Area Manager - UI Flows

> **Target Platform:** Mobile App (Android/iOS)
> **Design Style:** Oversight focused, similar to Owner but scoped to assigned stations
> **Key Difference:** Area Manager has FULL administrative access for assigned stations, inheriting all permissions of a Station Manager.

---

## Flow 1: Login

### Screen 1.1: Login Screen
**Same as other roles - OTP based authentication**

---

## Flow 2: Home / Dashboard

### Screen 2.1: Dashboard Home
**Purpose:** Overview of assigned stations (read-only)

**Visual Layout:**
- Top bar: "PetrolBook" logo, notification bell, profile icon
- Welcome: "Hello, [Area Manager Name]"
- Subtitle: "Managing 3 stations"
- Date range selector: "Last 7 Days ▼"

**Station Selector:**
- Horizontal pill buttons: "All My Stations" | "Station 1" | "Station 2" | "Station 3"
- Only shows stations assigned to this area manager

---

**Section 1: Key Metrics Row (horizontal scroll cards)**

**Card 1: Total Revenue**
- Big number: "₹18,45,000"
- Trend indicator
- Scope: Assigned stations only

**Card 2: Total Expenses**
- Big number: "₹2,10,000"

**Card 3: Net Profit**
- Big number: "₹16,35,000"

**Card 4: Credit Outstanding**
- Big number: "₹85,000"
- Subtext: "15 customers"

**Card 5: Variance Alerts**
- Big number: "2"
- Subtext: "tanks flagged"
- Red if > 0

---

**Section 2: Fuel Sales Chart**

**Chart Type:** Stacked bar or line chart

**Visual:**
- Same as Owner but filtered to assigned stations
- X-axis: Days
- Y-axis: Volume or Revenue
- Legend: Petrol, Diesel, Premium

---

**Section 3: Revenue vs Expenses Donut**

**Same as Owner but scoped to assigned stations**

---

**Section 4: Station Status Cards**

**Card format:**
- Station name: "HP Petrol - T Nagar"
- Today's status indicators:
  - ✓ "Reports submitted" (green)
  - ⚠️ "1 variance flagged" (yellow)
  - ⚠️ "₹5,000 credit overdue" (yellow)
- Bank balance: "₹3,20,000" (last updated)
- Tap → Navigate to station detail

---

**Section 5: Attendance Overview**

**Quick View:**
- "Today: 8 present, 1 half, 1 absent"
- "Tap to see who worked"
- Tap → Navigate to attendance screen

---

**Bottom Navigation:**
- Dashboard (active)
- Stations
- Attendance
- Credits
- Profile

---

## Flow 3: Station Detail View (Read-Only)

### Screen 3.1: Station Overview
**Purpose:** Detailed view of single station (read-only)

**Visual Layout:**
- Top bar: Back arrow, Station name: "HP Petrol - T Nagar"
- Badge: "READ ONLY" (subtle indicator)
- Date range selector

**Metrics Cards (read-only):**
- Revenue, Expenses, Profit, Credits, Variances

**Fuel Sales Chart**

**Revenue Donut**

**Staff List:**
- Name, role, shifts worked
- Tap → View attendance calendar

**Recent Reports:**
- Last 5 daily reports
- Tap → View report detail

**Note: No action buttons anywhere - purely view only**

---

### Screen 3.2: Daily Report View (Read-Only)
**Purpose:** View submitted daily report

**Visual Layout:**
- Same as Owner's report view
- Top bar: Back arrow, Title: "Report - 9 Dec 2024"

**All sections (read-only):**
- Fuel Sales table
- Payment Collection breakdown
- Stock Status with variance indicators
- Lubricant Sales
- Expenses
- Shortages
- Credits Given
- Bank Balance
- Attendance

**No action buttons - view only**

---

## Flow 4: Attendance View (Read-Only)

### Screen 4.1: Attendance Dashboard
**Purpose:** View attendance across assigned stations

**Visual Layout:**
- Top bar: Back arrow, Title: "Attendance"
- Month selector: "< December 2024 >"
- Station filter: Dropdown (assigned stations only)

**Summary Cards:**
- Total Shifts: 120 (across assigned stations)
- Present: 108
- Half: 6
- Absent: 6

**Staff List:**

**Card format:**
- Name: "Raju Kumar"
- Station: "T Nagar"
- Role: "Sales Boy"
- Attendance: "22/26 shifts"
- Progress bar

**Tap → View calendar (read-only)**

---

### Screen 4.2: Staff Attendance Calendar (Read-Only)
**Purpose:** View individual attendance

**Visual Layout:**
- Top bar: Back arrow, Title: "Raju Kumar"

**Calendar Grid:**
- Color-coded days (green/yellow/red)

**Summary:**
- Present: 22
- Half: 2
- Absent: 4

**Salary Info (read-only):**
- Gross, Deductions, Net

**No action buttons**

---

## Flow 5: Credits View (Read-Only)

### Screen 5.1: Credits Dashboard
**Purpose:** View customer credits for assigned stations

**Visual Layout:**
- Top bar: Back arrow, Title: "Customer Credits"
- Station filter: Dropdown (assigned stations only)

**Summary Cards:**
- Total Outstanding: ₹85,000
- Overdue: ₹8,000

**Customer List:**

**Card format:**
- Customer name
- Vehicle number
- Outstanding amount
- Station
- Overdue badge if applicable

**Tap → View ledger (read-only)**

---

### Screen 5.2: Customer Ledger (Read-Only)
**Purpose:** View customer transaction history

**Same as Owner's view - no action buttons**

---

## Flow 6: Exceptions / Alerts View

### Screen 6.1: Alerts Dashboard
**Purpose:** View flagged items across assigned stations

**Visual Layout:**
- Top bar: Back arrow, Title: "Alerts"
- Filter tabs: "All" | "Variance" | "Credit" | "Shortages"

**Alert Cards:**

**Card 1: Variance Alert**
- Icon: Warning triangle (red)
- "Tank 1 - Petrol | T Nagar"
- "Variance: -50 L"
- "9 Dec 2024"
- Tap → View report for that day

**Card 2: Overdue Credit**
- Icon: Clock (yellow)
- "Suresh Kumar | ₹5,000"
- "Overdue by 35 days"
- "Station: Anna Nagar"
- Tap → View customer ledger

**Card 3: Repeated Shortage**
- Icon: Alert (yellow)
- "Raju Kumar | 3 shortages this week"
- "Total: ₹850"
- "Station: T Nagar"

**Note: All read-only - area manager can only view, not take action**

---

## Flow 7: Profile

### Screen 7.1: Profile Screen
**Purpose:** View profile and settings

**Visual Layout:**
- Profile avatar
- Name: "Muthu Raman"
- Phone: "+91 87654 32109"
- Role: "Area Manager"
- Assigned Stations: "3 stations"

**Assigned Stations List:**
- HP Petrol - T Nagar
- HP Petrol - Anna Nagar
- IOC - Adyar

**Options:**
- "Notification Preferences"
- "Change Language"
- "Help & Support"
- "Logout"

---

## Key Differences from Owner

| Feature | Owner | Area Manager |
|---------|-------|--------------|
| View all stations | ✓ | Only assigned |
| Edit station config | ✓ | ✗ |
| Invite users | ✓ | ✗ |
| Manage stations | ✓ | ✗ |
| Export reports | ✓ | ✗ |
| View dashboards | ✓ | ✓ (scoped) |
| View reports | ✓ | ✓ (scoped) |
| View attendance | ✓ | ✓ (scoped) |
| View credits | ✓ | ✓ (scoped) |

---

## Navigation Summary

```
Bottom Nav:
├── Dashboard (Flow 2)
│   ├── Station Cards → Station Detail (Flow 3)
│   └── Metrics → Scoped views
├── Stations (Flow 3)
│   └── Daily Reports → Report View
├── Attendance (Flow 4)
├── Credits (Flow 5)
└── Profile (Flow 7)
```

---

## Design Notes for AI

1. **Read-Only Indicator:** Subtle "View Only" badge or muted action areas to indicate no edit capability
2. **Scoped Data:** All data filtered to assigned stations only - never show unassigned stations
3. **No FABs or Action Buttons:** Unlike Station Manager, no floating action buttons for adding/editing
4. **Same Visual Language:** Use same card styles, charts, and color coding as Owner for consistency
5. **Reduced Navigation:** Fewer menu items since no management functions

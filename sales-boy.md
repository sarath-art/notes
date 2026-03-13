# Sales Boy - UI Flows

> **Target Platform:** Mobile App (Android/iOS)
> **Design Style:** Clean, minimal, large touch targets for field use
> **Key Principle:** Each screen description starts with where the user is coming from

---

## Flow 1: Login & Role Selection

### Screen 1.1: Splash Screen
**Context:** User opens the app for the first time or after app restart.

**Visual Layout:**
- Full screen with app logo "PetrolBook" centered
- Tagline below: "Petrol Station Management"
- Loading spinner (brief, then auto-navigate)

**Auto-Navigation:**
- If user has valid session → Navigate to Role Selection (Screen 1.4)
- If no session → Navigate to Login (Screen 1.2)

---

### Screen 1.2: Login Screen
**Context:** User has no active session. Needs to authenticate.

**Visual Layout:**
- App logo at top (20% of screen height)
- "PetrolBook" title below logo
- Spacer
- **Phone Number Input:**
  - Label: "Enter your mobile number"
  - Input field with "+91" prefix (non-editable)
  - Placeholder: "98765 43210"
  - Numeric keyboard
- **Primary Button:** "Send OTP" (full width, bottom)
- Footer text: "Contact your manager if you need access"

**User Actions:**
1. User enters 10-digit phone number
2. User taps "Send OTP"

**Transitions:**
- On valid number → Navigate to OTP Screen (Screen 1.3)
- On invalid → Show inline error "Please enter a valid 10-digit number"

---

### Screen 1.3: OTP Verification Screen
**Context:** User tapped "Send OTP" on Login Screen. OTP sent to their phone.

**Visual Layout:**
- Back arrow (top left) → Returns to Login Screen
- Title: "Verify OTP"
- Subtitle: "Enter the 6-digit code sent to +91 98765 43210"
- **OTP Input:** 6 separate boxes, auto-focus on first, auto-advance on entry
- **Resend Link:** "Resend OTP" (greyed out with 30s countdown, then tappable)
- **Primary Button:** "Verify" (full width)

**User Actions:**
1. User enters 6-digit OTP
2. User taps "Verify"

**Transitions:**
- On correct OTP → Navigate to Role Selection (Screen 1.4)
- On wrong OTP → Show error "Invalid OTP. Please try again." with shake animation
- On tap "Resend OTP" → Re-send OTP, reset countdown

---

### Screen 1.4: Role Selection Screen
**Context:** User successfully logged in OR app opened with existing session. User must choose which role to act as.

**Visual Layout:**
- Top section:
  - Profile avatar (initials or photo)
  - Name: "Raju Kumar"
  - Phone: "+91 98765 43210"
- Divider
- Section title: "Select Role"
- **Role Cards (vertical list):**

**Role Card Format:**
```
┌─────────────────────────────────────┐
│ 👤 Sales Boy                        │
│ IOCL Petrol - Anna Nagar              │
│ [Select →]                          │
└─────────────────────────────────────┘
```

**Example with multiple roles:**
- Card 1: "Sales Boy" | "IOCL Petrol - Anna Nagar" | [Select →]
- Card 2: "Sales Boy" | "IOC - T Nagar" | [Select →]
- Card 3: "Station Manager" | "IOCL Petrol - Velachery" | [Select →]

**Visual Distinctions:**
- Sales Boy cards: Blue accent
- Station Manager cards: Green accent
- Owner cards: Purple accent

**User Actions:**
1. User taps on a role card

**Transitions:**
- On tap "Sales Boy" role → Navigate to Sales Boy Home (Screen 2.1)
- On tap "Station Manager" role → Navigate to Station Manager Home
- On tap "Owner" role → Navigate to Owner Dashboard

---

### Screen 1.5: Role Switcher (Accessible from any screen)
**Context:** User is in any screen and wants to switch to a different role. Accessed via profile icon in top-right of any screen.

**Visual Layout (Bottom Sheet):**
- Header: "Switch Role"
- Current role highlighted with checkmark
- List of other available roles
- "Switch" button next to each role

**User Actions:**
1. User taps on a different role

**Transitions:**
- On tap → Navigate to that role's Home screen
- Current role's unsaved data shows warning: "You have unsaved changes. Discard?"

---

## Flow 2: Sales Boy Home Dashboard

### Screen 2.1: Home Screen
**Context:** User selected "Sales Boy" role from Role Selection OR switched to Sales Boy role. This is the main hub.

**Visual Layout:**

**Top Bar:**
- Left: Station name "IOCL Petrol - Anna Nagar"
- Right: Profile icon (tap → opens Role Switcher)

**Greeting Section:**
- "Hello, Raju 👋"
- Subtitle: "Submit your sales report"

**Primary Action Card (Hero, prominent):**
```
┌─────────────────────────────────────┐
│  ⛽ Submit Sales Report             │
│                                     │
│  Enter your shift readings          │
│  and payment details                │
│                                     │
│              [Start →]              │
└─────────────────────────────────────┘
```
- Large card, primary color (blue), centered
- Icon: Fuel pump
- Tappable entire card

**Secondary Cards (2x2 grid below):**

**Card 1: My Submissions**
- Icon: 📋 Clipboard
- Title: "My Submissions"
- Subtitle: "View past reports"

**Card 2: My Earnings**
- Icon: 💰 Money bag
- Title: "My Earnings"
- Subtitle: "Salary & attendance"

**Card 3: Outstanding Dues**
- Icon: ⚠️ Warning (if dues > 0) or ✓ Check (if clear)
- Title: "Outstanding Dues"
- Subtitle: "₹1,500 pending" or "All clear!"
- Red accent if dues exist

**Card 4: Profile**
- Icon: 👤 Person
- Title: "Profile"
- Subtitle: "Settings & help"

**Bottom Navigation:**
- Home (active) | Submissions | Earnings | Profile

---

## Flow 3: Submit Sales Report

### Screen 3.1: Shift Details Entry
**Context:** User is on Home Screen (2.1). User taps "Submit Sales Report" card. This screen appears.

**Visual Layout:**
- Top Bar: Back arrow (← Home) | Title: "Submit Sales Report"
- Progress indicator: Step 1 of 4 (●○○○)

**Form Section:**

**Shift Timing:**
- Label: "Shift Start"
- Date picker: "14 Dec 2024" (default: today)
- Time picker: "06:00 AM"

- Label: "Shift End"
- Date picker: "14 Dec 2024"
- Time picker: "06:00 PM"

**Fuel Prices Section:**
- Section title: "Today's Fuel Prices (₹ per litre)"
- Note: "These prices will apply to all nozzle readings"

- Row 1: "Petrol" | Input: "96.50" | Pre-filled from last entry
- Row 2: "Diesel" | Input: "87.00" | Pre-filled from last entry
- Row 3: "XP95 Premium" | Input: "102.50" | Pre-filled from last entry

(Fuel types shown based on station configuration)

**Primary Button (sticky at bottom):**
- "Next: Enter Nozzle Readings →"

**User Actions:**
1. User sets shift start date/time
2. User sets shift end date/time
3. User verifies/edits fuel prices
4. User taps "Next"

**Validation:**
- End time must be after start time
- All price fields required
- Prices must be > 0

**Transitions:**
- On "Next" → Navigate to Nozzle List (Screen 3.2)
- On Back arrow → Return to Home (discard data with confirmation)

---

### Screen 3.2: Nozzle List
**Context:** User completed shift details (Screen 3.1). User tapped "Next". Now sees list of all nozzles to enter readings.

**Visual Layout:**
- Top Bar: Back arrow (← Shift Details) | Title: "Nozzle Readings"
- Progress indicator: Step 2 of 4 (●●○○)

**Shift Summary Banner:**
- "Shift: 14 Dec, 6:00 AM - 6:00 PM"
- "Petrol: ₹96.50 | Diesel: ₹87.00 | XP95: ₹102.50"

**Nozzle Cards (grouped by pump):**

**Section: Pump 1 - Petrol**
```
┌─────────────────────────────────────┐
│ Nozzle 1                    [Enter] │
│ Status: Not entered                 │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Nozzle 2                    [Enter] │
│ Status: ✓ Entered (550 L)           │
│ Amount: ₹53,075                     │
└─────────────────────────────────────┘
```

**Section: Pump 2 - Diesel**
```
┌─────────────────────────────────────┐
│ Nozzle 3                    [Enter] │
│ Status: Not entered                 │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Nozzle 4                    [Enter] │
│ Status: Not entered                 │
└─────────────────────────────────────┘
```

**Card States:**
- Not entered: Grey border, "Enter" button (primary)
- Entered: Green border with checkmark, shows volume & amount, "Edit" button (secondary)

**Lubricant Section (after nozzles):**
```
┌─────────────────────────────────────┐
│ 🛢️ Lubricant Sales         [Enter] │
│ Status: Not entered                 │
└─────────────────────────────────────┘
```

**Dip Reading Section (New):**
```
┌─────────────────────────────────────┐
│ 📏 Dip Readings            [Enter] │
│ Status: Not entered                 │
└─────────────────────────────────────┘
```

**Summary Footer (sticky):**
- "Nozzles: 2 of 4 entered"
- "Total Sales: ₹53,075"

**Primary Button (sticky at bottom, shows when all nozzles and dip entered):**
- Initially disabled: "Enter all readings to continue"
- When all entered: "Next: Payment Details →" (enabled, primary)

**User Actions:**
1. User taps "Enter" on any nozzle card → Goes to Nozzle Reading Entry (Screen 3.3)
2. User taps "Edit" on entered nozzle → Goes to Nozzle Reading Entry with pre-filled data
3. User taps "Enter" on Lubricant Sales → Goes to Lubricant Entry (Screen 3.4)
4. User taps "Enter" on Dip Readings → Goes to Dip Entry (Screen 3.8)
5. User taps "Next: Payment Details" when all complete

**Transitions:**
- On tap nozzle "Enter/Edit" → Navigate to Nozzle Reading Entry (Screen 3.3)
- On tap lubricant "Enter" → Navigate to Lubricant Entry (Screen 3.4)
- On tap "Next: Payment Details" → Navigate to Payment Details (Screen 3.5)
- On Back arrow → Return to Shift Details (data preserved)

---

### Screen 3.3: Nozzle Reading Entry
**Context:** User is on Nozzle List (Screen 3.2). User tapped "Enter" or "Edit" on a specific nozzle. Now entering readings for that nozzle.

**Visual Layout:**
- Top Bar: Back arrow (← Nozzle List) | Title: "Nozzle 1 - Petrol"
- Fuel type badge with color indicator

**Nozzle Info Card:**
- "Nozzle 1 | Pump 1 | Petrol"
- "Price: ₹96.50 per litre" (from shift details)

**Form Section:**

**Opening Reading:**
- Label: "Opening Meter Reading"
- Large numeric input field
- Placeholder: "e.g., 45230"
- Helper text: "Enter the meter value at shift start"

**Closing Reading:**
- Label: "Closing Meter Reading"
- Large numeric input field
- Placeholder: "e.g., 45780"
- Helper text: "Enter the current meter value"

**Auto-Calculated Section (read-only, highlighted box):**
- Appears after both readings entered
- "Volume Sold: 550 L" (closing - opening)
- "Amount: ₹53,075" (volume × price)

**Primary Button:**
- "Save & Return to List"

**User Actions:**
1. User enters opening reading
2. User enters closing reading
3. System auto-calculates volume and amount
4. User taps "Save & Return to List"

**Validation:**
- Closing must be >= Opening
- Both fields required

**Transitions:**
- On "Save & Return" → Navigate back to Nozzle List (Screen 3.2), nozzle marked as entered
- On Back arrow → Return to Nozzle List (discard changes with confirmation if edited)

---

### Screen 3.4: Lubricant Sales Entry
**Context:** User is on Nozzle List (Screen 3.2). User tapped "Enter" on Lubricant Sales card. Now entering lubricant sales.

**Visual Layout:**
- Top Bar: Back arrow (← Nozzle List) | Title: "Lubricant Sales"

**Lubricant List (if items already added):**
```
┌─────────────────────────────────────┐
│ Castrol Activ 1L         × 2  ₹900 │
│                           [Remove] │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Shell Advance 500ml      × 1  ₹280 │
│                           [Remove] │
└─────────────────────────────────────┘
```

**Add Lubricant Section:**
- "+ Add Lubricant" button (opens bottom sheet)

**Bottom Sheet: Add Lubricant**
- Product dropdown: "Select Product" → List of configured lubricants
- Quantity: Numeric stepper (1, 2, 3...)
- Price: Pre-filled from config, editable
- "Add" button

**Summary:**
- "Total Lubricant Sales: ₹1,180"

**Primary Button:**
- "Save & Return to List"

**User Actions:**
1. User taps "+ Add Lubricant"
2. Selects product, enters quantity
3. Taps "Add" to add to list
4. Repeats for more items
5. Taps "Save & Return"

**Transitions:**
- On "Save & Return" → Navigate back to Nozzle List (Screen 3.2)
- On Back arrow → Return to Nozzle List

---

### Screen 3.8: Dip Reading Entry (New)
**Context:** User is on Nozzle List (Screen 3.2). User tapped "Enter" on Dip Readings card.

**Visual Layout:**
- Top Bar: Back arrow (← Nozzle List) | Title: "Dip Readings"

**Tank Cards:**

**Tank 1 - Petrol:**
```
┌─────────────────────────────────────┐
│ 🛢️ Tank 1 - Petrol                  │
│ Last Dip: 4,500 L                   │
│                                     │
│ Today's Dip Reading:                │
│ ┌─────────────────────┐             │
│ │      6,980          │ L           │
│ └─────────────────────┘             │
│                                     │
│ Expected: 7,050 L                   │
│ Variance: -70 L                     │
└─────────────────────────────────────┘
```

**If variance > 10L, show:**
- Warning icon with "Variance exceeds 10L"
- Note field (required): "Add a note explaining variance"

**Primary Button:**
- "Save & Return to List"

**User Actions:**
1. User enters dip reading for each tank
2. User adds note if variance is high
3. User taps "Save & Return"

**Transitions:**
- On "Save & Return" → Navigate back to Nozzle List (Screen 3.2)
- On Back arrow → Return to Nozzle List

---

### Screen 3.5: Payment Details Entry
**Context:** User is on Nozzle List (Screen 3.2). All nozzles entered. User tapped "Next: Payment Details". Now entering payment breakdown.

**Visual Layout:**
- Top Bar: Back arrow (← Nozzle List) | Title: "Payment Details"
- Progress indicator: Step 3 of 4 (●●●○)

**Sales Summary Card (read-only):**
```
┌─────────────────────────────────────┐
│ Shift: 14 Dec, 6:00 AM - 6:00 PM   │
├─────────────────────────────────────┤
│ Fuel Sales         ₹1,85,000       │
│ Lubricant Sales    ₹1,180          │
│ ─────────────────────────────────  │
│ Total Expected     ₹1,86,180       │
└─────────────────────────────────────┘
```

**Payment Breakdown Form:**

**Cash Collected:**
- Label: "Cash (₹)"
- Large numeric input
- Placeholder: "0"

**UPI Received:**
- Label: "PhonePe / GPay / UPI (₹)"
- Large numeric input
- Placeholder: "0"

**Card Payments:**
- Label: "Card (₹)"
- Large numeric input
- Placeholder: "0"

**Loans/Credits Section:**
- Section title: "Loans Given to Customers"
- "+ Add Loan" button

**Loan Entry (Bottom Sheet when "+ Add Loan" tapped):**
- Customer Name: Text input or search existing
- Phone (optional): Numeric input
- Vehicle Number (optional): Text input
- Amount: Numeric input
- Description: Text input (e.g., "Regular customer, lorry driver")
- "Add Loan" button

**Added Loans List:**
```
┌─────────────────────────────────────┐
│ Suresh Kumar          ₹2,000       │
│ TN 01 CD 5678                      │
│                        [Remove]    │
└─────────────────────────────────────┘
```

**Running Total Section (sticky, just above button):**
```
┌─────────────────────────────────────┐
│ Cash         ₹1,50,000             │
│ UPI          ₹30,000               │
│ Card         ₹5,000                │
│ Loans        ₹2,000                │
│ ─────────────────────────────────  │
│ Total Entered    ₹1,87,000         │
│ Expected         ₹1,86,180         │
│ ─────────────────────────────────  │
│ Difference       +₹820 (Overage)   │  ← Green if overage/match
│ OR                                 │
│ Difference       -₹1,180 (Short)   │  ← Red if shortage
└─────────────────────────────────────┘
```

**Shortage Handling (shows if Total Entered < Expected):**
- Warning box: "⚠️ You have a shortage of ₹1,180"
- "Add as your loan" button → Opens bottom sheet

**Add Self as Loan (Bottom Sheet):**
- Name: Pre-filled with user's name (read-only)
- Amount: Pre-filled with shortage amount
- Description: Text input
- Placeholder: "e.g., Missing from shift on 14 Dec 2024"
- "Add" button

**Primary Button:**
- If balanced: "Review & Submit →"
- If shortage and not assigned: "You must account for the shortage" (disabled)
- If shortage assigned to self: "Review & Submit →"

**User Actions:**
1. User enters cash, UPI, card amounts
2. User adds customer loans if any
3. If shortage exists, user adds self as loan with description
4. User taps "Review & Submit"

**Transitions:**
- On "Review & Submit" → Navigate to Review Screen (Screen 3.6)
- On Back arrow → Return to Nozzle List (data preserved)

---

### Screen 3.6: Review & Submit
**Context:** User is on Payment Details (Screen 3.5). User tapped "Review & Submit". Final review before submission.

**Visual Layout:**
- Top Bar: Back arrow (← Payment Details) | Title: "Review Report"
- Progress indicator: Step 4 of 4 (●●●●)

**Full Report Summary:**

**Section 1: Shift Details**
- Date: 14 December 2024
- Time: 6:00 AM - 6:00 PM
- Fuel Prices: Petrol ₹96.50, Diesel ₹87.00, XP95 ₹102.50

**Section 2: Nozzle Readings**
```
| Nozzle | Fuel   | Opening | Closing | Volume | Amount   |
|--------|--------|---------|---------|--------|----------|
| 1      | Petrol | 45,230  | 45,780  | 550 L  | ₹53,075  |
| 2      | Petrol | 32,100  | 32,450  | 350 L  | ₹33,775  |
| 3      | Diesel | 28,500  | 29,000  | 500 L  | ₹43,500  |
| 4      | Diesel | 15,200  | 15,800  | 600 L  | ₹52,200  |
```
- **Total Fuel Sales: ₹1,82,550**

Section 3: Lubricant Sales
- Castrol Activ 1L × 2 = ₹900
- Shell Advance 500ml × 1 = ₹280
- **Total Lubricants: ₹1,180**

**Section 4: Dip Readings**
- Tank 1 (Petrol): 6,980 L (Variance: -70L ⚠️)
- Tank 2 (Diesel): 4,100 L (Variance: +3L ✓)

**Section 5: Payment Breakdown**
- Cash: ₹1,50,000
- UPI: ₹30,000
- Card: ₹5,000
- Loans to Customers:
  - Suresh Kumar: ₹2,000
  - Raju Kumar (Self - Missing from shift): ₹1,730
- **Total Collected + Loans: ₹1,88,730**

**Section 6: Summary**
- Total Sales: ₹1,83,730
- Total Accounted: ₹1,88,730
- Status: ✓ Balanced

**Edit Links:**
- Each section has a small "Edit" link → Returns to that step

**Primary Button:**
- "Submit Report" (prominent, full width)

**User Actions:**
1. User reviews all details
2. User taps "Edit" if corrections needed → Goes to respective screen
3. User taps "Submit Report"

**Transitions:**
- On "Submit Report" → Show confirmation (Screen 3.7)
- On "Edit" links → Navigate to respective edit screen
- On Back arrow → Return to Payment Details

---

### Screen 3.7: Submission Confirmation
**Context:** User tapped "Submit Report" on Review Screen (3.6). Report successfully submitted.

**Visual Layout:**
- Large green checkmark animation (centered)
- Title: "Report Submitted!"
- Subtitle: "Pending approval from Station Manager"

**Summary Card:**
- Shift: 14 Dec 2024, 6:00 AM - 6:00 PM
- Total Sales: ₹1,83,730
- Status: Pending Approval

**Note (if shortage was self-assigned):**
- "₹1,730 added to your outstanding dues"

**Buttons:**
- "View Submission" (secondary) → Goes to Submission Detail
- "Go to Home" (primary) → Returns to Home

---

## Flow 4: View My Submissions

### Screen 4.1: Submissions List
**Context:** User is on Home Screen (2.1). User taps "My Submissions" card OR taps "Submissions" in bottom nav. Shows all past submissions.

**Visual Layout:**
- Top Bar: Title: "My Submissions"

**Tab Bar:**
- "Today" | "All"
- Underline indicates active tab

---

**TODAY Tab (Default):**

If submissions exist for today:
```
┌─────────────────────────────────────┐
│ 📋 Shift Report                     │
│ 14 Dec 2024, 6:00 AM - 6:00 PM     │
│ Total: ₹1,83,730                   │
│ Status: ⏳ Pending Approval         │
│                           [View →] │
└─────────────────────────────────────┘
```

Status badges:
- "⏳ Pending Approval" (yellow)
- "✓ Approved" (green)
- "↩️ Returned for Correction" (red)

If no submissions today:
- Empty state: "No submissions today"
- "Submit Sales Report" button

---

**ALL Tab:**

Shows all past submissions grouped by date:

**This Week:**
- 14 Dec 2024 | Day Shift | ₹1,83,730 | Pending
- 13 Dec 2024 | Day Shift | ₹1,95,000 | Approved
- 12 Dec 2024 | Day Shift | ₹1,72,500 | Approved

**Last Week:**
- 10 Dec 2024 | Day Shift | ₹1,88,000 | Approved
- 9 Dec 2024 | Day Shift | ₹1,65,200 | Approved

**Scroll to load more**

**User Actions:**
1. User taps on a submission → Goes to Submission Detail

**Transitions:**
- On tap submission → Navigate to Submission Detail (Screen 4.2)

---

### Screen 4.2: Submission Detail
**Context:** User is on Submissions List (Screen 4.1). User tapped on a submission. Shows full details.

**Visual Layout:**
- Top Bar: Back arrow (← Submissions) | Title: "Report Details"

**Status Banner:**
- "⏳ Pending Approval" (yellow background)
- OR "✓ Approved by Rajesh on 14 Dec, 7:00 PM" (green)
- OR "↩️ Returned - Please correct and resubmit" (red)

**If Returned - Show Reason:**
- Red box: "Reason: Opening reading on Nozzle 2 doesn't match previous closing"
- "Edit & Resubmit" button (only for today's submissions)

**Section 1: Shift Details**
- Date: 14 December 2024
- Shift: 6:00 AM - 6:00 PM
- Fuel Prices: Petrol ₹96.50, Diesel ₹87.00, XP95 ₹102.50

**Section 2: Nozzle Readings (Expandable)**
- Tap to expand/collapse
- Shows table of all nozzle readings

**Section 3: Lubricant Sales (Expandable)**
- List of lubricants sold

**Section 4: Payment Breakdown**
- Cash: ₹1,50,000
- UPI: ₹30,000
- Card: ₹5,000
- Loans: ₹3,730 (2 entries)

**Section 5: Loans Given**
- Suresh Kumar | TN 01 CD 5678 | ₹2,000
- Raju Kumar (Self) | Missing from 14 Dec | ₹1,730

**Action Buttons (only for today's pending submissions):**
- "Edit Report" (secondary)

**For past submissions:**
- No action buttons (read-only view)

**User Actions:**
1. For today's pending: User can tap "Edit Report" → Goes back to edit flow
2. For past submissions: View only

**Transitions:**
- On "Edit Report" → Navigate to Nozzle List (Screen 3.2) with data pre-filled
- On "Edit & Resubmit" (if returned) → Navigate to Nozzle List
- On Back arrow → Return to Submissions List

---

## Flow 5: View Earnings & Salary

### Screen 5.1: Earnings Overview
**Context:** User is on Home Screen (2.1). User taps "My Earnings" card OR taps "Earnings" in bottom nav.

**Visual Layout:**
- Top Bar: Title: "My Earnings"
- Month selector: "< December 2024 >" (swipeable)

**Summary Cards (horizontal scroll):**

**Card 1: Shifts Worked**
- Big number: "22"
- Label: "Shifts Worked"
- Subtext: "out of 26 so far"

**Card 2: Per Shift Rate**
- Big number: "₹600"
- Label: "Per Shift"

**Card 3: Gross Earnings**
- Big number: "₹13,200"
- Label: "Gross Earned"
- Calculation: "22 × ₹600"

**Earnings Card (prominent):**
```
┌─────────────────────────────────────┐
│ Gross Earnings        ₹13,200      │
│ ─────────────────────────────────  │
│ Paid So Far           ₹8,000       │
│ Remaining             ₹5,200       │
└─────────────────────────────────────┘
```

**Note Box:**
- "Outstanding dues are managed separately by your Station Manager"
- Link: "View Outstanding Dues →"

**Attendance Calendar:**
- Monthly grid showing shifts worked
- Green: Worked full shift
- Yellow: Half shift
- Grey: Not worked / Not scheduled
- Tap on date → Shows shift details if available

**User Actions:**
1. User can swipe month to see past earnings
2. User taps "View Outstanding Dues" → Goes to Outstanding Dues (Screen 6.1)
3. User taps on calendar date → Shows shift info

**Transitions:**
- On "View Outstanding Dues" → Navigate to Outstanding Dues (Screen 6.1)
- On Back or Home → Return to Home

---

## Flow 6: View Outstanding Dues

### Screen 6.1: Outstanding Dues List
**Context:** User is on Home Screen (2.1) and taps "Outstanding Dues" card. OR user taps "View Outstanding Dues" link from Earnings screen.

**Visual Layout:**
- Top Bar: Back arrow (← Home or Earnings) | Title: "Outstanding Dues"

**Summary Card:**
```
┌─────────────────────────────────────┐
│ Total Outstanding      ₹1,730      │
│ ─────────────────────────────────  │
│ Pending settlement by Manager      │
└─────────────────────────────────────┘
```

**Dues List:**

```
┌─────────────────────────────────────┐
│ Missing from shift - 14 Dec 2024   │
│ Added on: 14 Dec 2024              │
│ Amount: ₹1,730                     │
│ Status: ⏳ Pending                  │
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Cash handling error - 10 Dec 2024  │
│ Added on: 10 Dec 2024              │
│ Amount: ₹500                       │
│ Status: ✓ Settled on 12 Dec        │
└─────────────────────────────────────┘
```

**Status Types:**
- "⏳ Pending" - Not yet settled
- "✓ Settled on [date]" - Manager marked as paid/resolved

**Info Note:**
- "These are shortages attributed to you from your sales reports."
- "Contact your Station Manager to settle these."

**No action buttons - this is read-only for sales boy**

---

## Flow 7: Profile & Settings

### Screen 7.1: Profile Screen
**Context:** User taps "Profile" card on Home OR taps Profile in bottom nav.

**Visual Layout:**
- Top Bar: Title: "Profile"

**Profile Card:**
- Avatar (initials or photo)
- Name: "Raju Kumar"
- Phone: "+91 98765 43210"
- Role: "Sales Boy"
- Station: "IOCL Petrol - Anna Nagar"

**Options List:**
- "Switch Role" → Opens Role Switcher (Screen 1.5)
- "Change Language" → Opens language picker
- "Help & Support" → Opens support info
- "About" → App version info

**No logout button** (as per requirements - stays signed in)

---

## Navigation Summary

```
App Open
    │
    ├── Has Session? ────Yes───→ Role Selection (1.4)
    │                                  │
    │                                  ├── Select Sales Boy → Home (2.1)
    │                                  ├── Select Station Manager → SM Home
    │                                  └── Select Owner → Owner Dashboard
    │
    └── No Session ────→ Login (1.2) → OTP (1.3) → Role Selection (1.4)


Sales Boy Home (2.1)
    │
    ├── Submit Sales Report → Shift Details (3.1) → Nozzle List (3.2)
    │                              │
    │                              ├── Each Nozzle → Reading Entry (3.3) → Back
    │                              ├── Lubricants → Lube Entry (3.4) → Back
    │                              └── Payment Details (3.5) → Review (3.6) → Done (3.7)
    │
    ├── My Submissions → Submissions List (4.1) → Submission Detail (4.2)
    │
    ├── My Earnings → Earnings Overview (5.1) → Outstanding Dues (6.1)
    │
    └── Profile → Profile Screen (7.1) → Role Switcher (1.5)


Bottom Navigation:
├── Home (2.1)
├── Submissions (4.1)
├── Earnings (5.1)
└── Profile (7.1)
```

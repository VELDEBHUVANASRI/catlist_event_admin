# User Management Module - Visual Guide 🎨

---

## 📱 Page Layouts

### 1. User Management Main Page (`/user`)

```
┌──────────────────────────────────────────────────────────┐
│  🏠 Dashboard                                 [🔍] [👤]  │  <- Top Bar
├──────────────────────────────────────────────────────────┤
│ ▶ Vendor                    │                            │
│ ▶ User                      │  ╔═══════════════════════╗ │
│ ▶ Finance                   │  ║ User Management       ║ │
│ ▶ Analytics                 │  ║        + CREATE USER  ║ │
│ ▶ Messaging                 │  ╚═══════════════════════╝ │
│                             │                            │
│                             │  ┌─ Filters Section ─────┐ │
│                             │  │ [Week] [Month] [Year] │ │
│                             │  │ [📅 From] - [📅 To]   │ │
│                             │  │ [🔍 Search Email...]  │ │
│                             │  │ [Reset Filters]       │ │
│                             │  └───────────────────────┘ │
│                             │                            │
│                             │ ┌─ TABS ─────────────────┐ │
│                             │ │ Active Users (5) █████ │ │
│                             │ │ Blocked Users (2)      │ │
│                             │ ├────────────────────────┤ │
│                             │ │ Full Name │ Email │ .. │ │
│                             │ ├────────────────────────┤ │
│                             │ │ Rahul Sh. │ rahul@..  │ │
│                             │ │ [View Details]        │ │
│                             │ ├────────────────────────┤ │
│                             │ │ Priya Si. │ priya@..  │ │
│                             │ │ [View Details]        │ │
│                             │ └────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

---

### 2. User Details Page (`/user/details/:id`)

```
┌──────────────────────────────────────────────────────────┐
│ [← Back to Users]                    [🚫 Block User]     │
│                                                           │
│ ╔════════════════════════════════════════════════════════╗
│ ║  👤  │ Rahul Sharma                                    ║
│ ║  Avatar         Member since: 2024-08-15              ║
│ ║                                                        ║
│ ║  Email: rahul.sharma@email.com                        ║
│ ║  Mobile: +91-9876543210                              ║
│ ║  Address: 123 Main Street, Mumbai                    ║
│ ║  City: Mumbai                                         ║
│ ╚════════════════════════════════════════════════════════╝
│
│ Order History
│ ┌────────────────────────┐ ┌────────────────────────┐
│ │ ORD-001 (CATERING)     │ │ ORD-002 (PHOTOGRAPHY)  │
│ │ Taj Catering Services  │ │ Smile Studios          │
│ │ ₹25,000 | 2024-09-20   │ │ ₹18,000 | 2024-08-15   │
│ │ [📥 Invoice]           │ │ [📥 Invoice]           │
│ └────────────────────────┘ └────────────────────────┘
│
│ ┌────────────────────────┐ ┌────────────────────────┐
│ │ ORD-003 (DECORATION)   │ │ ORD-004 (MUSIC & ENT)  │
│ │ Bloom Decorators       │ │ DJ Pro Events          │
│ │ ₹12,000 | 2024-07-10   │ │ ₹15,000 | 2024-06-25   │
│ │ [📥 Invoice]           │ │ [📥 Invoice]           │
│ └────────────────────────┘ └────────────────────────┘
└──────────────────────────────────────────────────────────┘
```

### Block User Modal

```
        ┌──────────────────────────────┐
        │    Block User                │
        ├──────────────────────────────┤
        │                              │
        │ Are you sure you want to    │
        │ block this user? They will  │
        │ no longer be able to access │
        │ their account.              │
        │                              │
        ├──────────────────────────────┤
        │ [Cancel]      [Block User]  │
        └──────────────────────────────┘
```

---

### 3. User Registration Page (`/user/create`)

```
┌──────────────────────────────────────────────────────────┐
│ [← Back to Users]                                        │
│                                                           │
│              ╔═══════════════════════════════════╗       │
│              ║  Create User Account              ║       │
│              ║                                   ║       │
│              ║ Full Name *                       ║       │
│              ║ [_________________________]       ║       │
│              ║                                   ║       │
│              ║ Email (Verify) *  │ [Verify]     ║       │
│              ║ [_____________________]          ║       │
│              ║                                   ║       │
│              ║ Email OTP *                       ║       │
│              ║ [_________________________]       ║       │
│              ║                                   ║       │
│              ║ Mobile Number (Verify) * [Verify]║       │
│              ║ [_____________________]          ║       │
│              ║                                   ║       │
│              ║ Mobile OTP *                      ║       │
│              ║ [_________________________]       ║       │
│              ║                                   ║       │
│              ║ Password (8+ chars) *             ║       │
│              ║ [_________________________]       ║       │
│              ║                                   ║       │
│              ║ Confirm Password *                ║       │
│              ║ [_________________________]       ║       │
│              ║                                   ║       │
│              ║ [Back to Users]  [Sign Up]        ║       │
│              ╚═══════════════════════════════════╝       │
└──────────────────────────────────────────────────────────┘
```

---

## 🎯 User Journey Flowchart

```
START
  │
  ▼
┌─────────────────────┐
│ Login to Dashboard  │
└────────────┬────────┘
             │
             ▼
       ┌──────────────┐
       │ Click "User" │
       │    Sidebar   │
       └──────┬───────┘
              │
              ▼
    ┌─────────────────────┐
    │ User Management     │
    │ Main Page (/user)   │
    │ Active/Blocked Tabs │
    │ Filters             │
    └──┬─────────┬────┬───┘
       │         │    │
   View │ Create  │    │ Unblock
  Details│ User  │    │
   │     │       │    │
   ▼     ▼       ▼    ▼
┌──────┐ ┌─────┐ ┌──────────┐
│User  │ │Reg  │ │Unblock   │
│Details││Form │ │Modal     │
│      │ │     │ │Confirm   │
│Block?│ │Vali-│ └─────┬────┘
│Modal │ │date │       │
└──┬───┘ │Form │   Back to
   │     └──┬──┘    List
Continue  Success  ┌──────┐
Block     Toast    │Done  │
   │        │      └──────┘
   ▼        ▼
Blocked   List
 List     Updated
```

---

## 📊 Data Structure

### Active User Object
```javascript
{
  id: 1,
  fullName: "Rahul Sharma",
  email: "rahul.sharma@email.com",
  mobileNumber: "+91-9876543210",
  joinDate: "2024-08-15"
}
```

### Order Object
```javascript
{
  id: "ORD-001",
  serviceType: "Catering",
  vendorName: "Taj Catering Services",
  amountPaid: "₹25,000",
  dateOfService: "2024-09-20"
}
```

---

## 🎨 Color Palette

```
┌─────────────────────┬──────────────────┬────────────────┐
│ Element             │ Color Code       │ Visual         │
├─────────────────────┼──────────────────┼────────────────┤
│ Primary (Buttons)   │ #4da6ff          │ ████ Blue      │
│ Background          │ #e6f3ff          │ ████ Lt. Blue  │
│ Text                │ #003366          │ ████ Dk. Blue  │
│ Success (Unblock)   │ #10b981          │ ████ Green     │
│ Danger (Block)      │ #ef4444          │ ████ Red       │
│ Borders/Dividers    │ #ddd/#e0e0e0    │ ████ Gray      │
└─────────────────────┴──────────────────┴────────────────┘
```

---

## 📐 Responsive Breakpoints

### Desktop (1024px+)
```
┌──────────────────────────────────────────┐
│        Full 2-Column Layout               │
│  ┌──────────────┬──────────────┐         │
│  │   Form       │   Form       │         │
│  │   Field 1    │   Field 2    │         │
│  └──────────────┴──────────────┘         │
│  ┌──────────────┬──────────────┐         │
│  │   Form       │   Form       │         │
│  │   Field 3    │   Field 4    │         │
│  └──────────────┴──────────────┘         │
└──────────────────────────────────────────┘
```

### Tablet (768px)
```
┌──────────────────────────────────────────┐
│      1-Column Layout (Stacked)            │
│  ┌──────────────────────────────┐         │
│  │      Form Field 1            │         │
│  └──────────────────────────────┘         │
│  ┌──────────────────────────────┐         │
│  │      Form Field 2            │         │
│  └──────────────────────────────┘         │
│  ┌──────────────────────────────┐         │
│  │      Form Field 3            │         │
│  └──────────────────────────────┘         │
└──────────────────────────────────────────┘
```

### Mobile (480px)
```
┌──────────────────┐
│  Full-Width      │
│  ┌────────────┐  │
│  │ Form Field │  │
│  │      1     │  │
│  └────────────┘  │
│  ┌────────────┐  │
│  │ Form Field │  │
│  │      2     │  │
│  └────────────┘  │
│  ┌────────────┐  │
│  │ Button     │  │
│  │Full Width  │  │
│  └────────────┘  │
└──────────────────┘
```

---

## 🔄 State Management Flow

```
User Component
│
├─ State: activeTab ('active' | 'blocked')
├─ State: emailFilter (string)
├─ State: dateFilter ('all' | 'week' | 'month' | 'year' | 'custom')
├─ State: customDateStart (date string)
├─ State: customDateEnd (date string)
├─ State: activeUsers (array)
├─ State: blockedUsers (array)
│
└─ Functions:
   ├─ getFilteredUsers()
   ├─ handleResetFilters()
   ├─ handleUnblockUser()
   └─ navigate() to details page
```

---

## 🚀 Navigation Map

```
         App.js Routes
         │
    ┌────┼────┐
    │         │
   /user   /user/create
    │         │
 User.js  UserRegistration
 (Main)      Page.js
    │         │
    └─────┬───┘
          │
    /user/details/:id
          │
    UserDetailsPage.js
```

---

## ✅ Component Checklist

```
User.js
├─ Header ✅
│  ├─ Title
│  └─ Create Button
├─ Filters ✅
│  ├─ Date Filters (4)
│  ├─ Email Search
│  └─ Reset Button
├─ Tabs ✅
│  ├─ Active Users
│  └─ Blocked Users
└─ Table ✅
   ├─ Columns (4)
   ├─ Active Rows
   └─ Blocked Rows

UserDetailsPage.js
├─ Header ✅
│  ├─ Back Button
│  └─ Block Button
├─ User Card ✅
│  ├─ Avatar
│  ├─ User Info (6 fields)
│  └─ Member Since
├─ Orders ✅
│  └─ Order Cards (4 fields + download)
└─ Modal ✅
   ├─ Block Confirmation
   └─ Action Buttons

UserRegistrationPage.js
├─ Header ✅
│  └─ Back Button
├─ Form ✅
│  ├─ Full Name
│  ├─ Email + Verify
│  ├─ Email OTP
│  ├─ Mobile + Verify
│  ├─ Mobile OTP
│  ├─ Password
│  ├─ Confirm Password
│  └─ Validation Messages
└─ Buttons ✅
   ├─ Back to Users
   └─ Sign Up
```

---

## 📞 Quick Reference

| What | Where | How |
|------|-------|-----|
| Add User | /user/create | Click "Create User" button |
| View User | /user/details/:id | Click "View Details" |
| Block User | UserDetailsPage | Click "Block User", confirm |
| Unblock User | /user (Blocked tab) | Click "Unblock", confirm |
| Filter Users | /user | Use filter buttons/inputs |
| Go Back | Any page | Click "Back" button |

---

**This visual guide helps understand the complete User Management Module structure and user interactions!**
# Vendor Management System - Quick Start Guide

## 🚀 Quick Overview

The vendor management system has two main flows:

### 1️⃣ Vendor Registration (VendorCreate.js)
Vendors fill out a registration form → Data saved to MongoDB with status "Pending"

### 2️⃣ Admin Review (VendorRequest.js)
Admin sees pending vendors → Can approve or reject → Status updated in DB

---

## 📋 Key Files

```
Backend:
├── /server/src/models/Vendor.js ........................ MongoDB Schema
├── /server/src/app/api/vendors/route.js .............. POST (Create)
├── /server/src/app/api/vendors/pending/route.js ...... GET (Fetch Pending)
└── /server/src/app/api/vendors/[id]/route.js ........ PUT (Update Status)

Frontend:
├── /src/pages/Vendor/VendorCreate.js ................. Registration Form
├── /src/pages/Vendor/VendorRequest.js ............... Admin Display
└── /src/pages/Vendor/VendorRequest.css .............. Styling
```

---

## 🔌 API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/vendors` | Create new vendor |
| GET | `/api/vendors/pending` | Fetch pending vendors |
| GET | `/api/vendors/{id}` | Get vendor details |
| PUT | `/api/vendors/{id}` | Update vendor status |
| DELETE | `/api/vendors/{id}` | Delete vendor |

---

## 📊 Data Model

```javascript
{
  businessName: String,          // Required
  category: String,              // Required (Catering, Photography, etc.)
  email: String,                 // Required, Unique
  phone: String,                 // Required
  status: String,                // Pending (default), Approved, Rejected
  rejectionReason: String,       // Only if Rejected
  description: String,           // Optional
  address: String,               // Optional
  website: String,               // Optional
  createdAt: Date,               // Auto
  updatedAt: Date                // Auto
}
```

---

## 🎨 UI Components

### Vendor Request Table

```
┌──────────────────────────────────────────────────────────────────────┐
│ Business Name │ Category │ Email │ Phone │ View Details │ ✅ ❌    │
├──────────────────────────────────────────────────────────────────────┤
│ Great Catering│ Catering │...    │...    │ View Details │ ✅ ❌    │
│ Photo Studio  │ Photo... │...    │...    │ View Details │ ✅ ❌    │
└──────────────────────────────────────────────────────────────────────┘

✅ Approve (Green button, calls PUT with status: "Approved")
❌ Reject  (Red button, opens modal for rejection reason)
```

---

## 🛠️ How It Works

### Registration Flow
```
Vendor fills form
   ↓ (Validates all required fields)
   ↓ (Calls POST /api/vendors)
   ↓ (Backend checks for duplicate email)
   ↓ (Creates vendor with status: "Pending")
   ↓ (Shows success modal)
Done ✅
```

### Admin Approval Flow
```
Admin clicks "Approve"
   ↓ (Shows confirmation modal)
   ↓ (Calls PUT /api/vendors/{id} with status: "Approved")
   ↓ (Vendor removed from pending list)
   ↓ (Success toast notification)
Done ✅
```

### Admin Rejection Flow
```
Admin clicks "Reject"
   ↓ (Modal appears with reason textarea)
   ↓ (Admin enters reason)
   ↓ (Calls PUT /api/vendors/{id} with status: "Rejected" + reason)
   ↓ (Vendor removed from list)
   ↓ (Reason stored in database)
Done ✅
```

---

## 🔐 Required Environment Variables

**.env.local (Frontend):**
```
REACT_APP_API_BASE_URL=http://localhost:3000
```

**.env.local (Backend):**
```
MONGODB_URI=mongodb://localhost:27017/catalyst
```

---

## 🎯 Features by Component

### VendorCreate.js (Registration Form)
- ✅ Multi-section form (Business, Contact, Security, Documents)
- ✅ Real-time validation
- ✅ Email/Phone verification simulation
- ✅ File upload for documents
- ✅ Success modal confirmation
- ✅ Error toast notifications
- ✅ Disabled submit button while loading

### VendorRequest.js (Admin Display)
- ✅ Fetch and display pending vendors
- ✅ Search by business name
- ✅ Filter by category
- ✅ Loading spinner
- ✅ Error state with retry
- ✅ Approve/Reject with modals
- ✅ Real-time table updates
- ✅ Toast notifications
- ✅ Responsive design

### VendorRequest.css (Styling)
- ✅ Blue gradient theme
- ✅ Hover effects on buttons
- ✅ Smooth transitions
- ✅ Responsive breakpoints (1024px, 768px, 480px)
- ✅ Loading spinner animation
- ✅ Category badges
- ✅ Alternating row colors

---

## 🧪 Testing the System

### Test 1: Create a Vendor
1. Go to `/vendor/create`
2. Fill all required fields
3. Click "Create Account"
4. Should see success modal

### Test 2: View Pending Vendors
1. Go to `/vendor/requests`
2. Should see loading spinner briefly
3. Table should display created vendors

### Test 3: Approve a Vendor
1. Click ✅ button next to any vendor
2. Confirmation modal appears
3. Click "Confirm"
4. Vendor removed from list
5. Success notification appears

### Test 4: Reject a Vendor
1. Click ❌ button next to any vendor
2. Rejection modal appears with reason field
3. Enter rejection reason
4. Click "Confirm Rejection"
5. Vendor removed from list
6. Success notification appears

### Test 5: Search and Filter
1. Type in search box (filters by business name)
2. Select category from dropdown
3. Click "Reset" to clear filters

---

## 🐛 Debugging

### Check Console
```javascript
// Frontend console should show:
console.log('Fetching vendors...') // When loading
console.log('Error fetching vendors:', error) // If error occurs
```

### Check Network Tab
- POST /api/vendors (when creating)
- GET /api/vendors/pending (when viewing list)
- PUT /api/vendors/{id} (when approving/rejecting)

### Check MongoDB
```
// All vendors
db.vendors.find()

// Only pending
db.vendors.find({ status: "Pending" })

// Check duplicate email
db.vendors.findOne({ email: "test@example.com" })
```

---

## 🎨 Styling Reference

### Colors Used
```css
Primary Blue:      #4da6ff
Dark Blue:         #0073cc
Light Blue BG:     #f8fbff
Green (Approve):   #10b981 → #059669
Red (Reject):      #ef4444 → #dc2626
Border Gray:       #e0e0e0
Text Dark:         #1a1a1a
Text Light:        #6b7280
```

### Button Styles
```css
View Details: Blue gradient, padding 8px 16px, shadow effect
Approve:      Green gradient, 36x36px square, icon centered
Reject:       Red gradient, 36x36px square, icon centered
```

---

## 📱 Responsive Breakpoints

| Screen | Changes |
|--------|---------|
| Desktop (>1024px) | Full layout, all columns visible |
| Tablet (768-1024px) | Adjusted padding, font sizes reduced |
| Mobile (<768px) | Stack layout, full-width buttons |

---

## ⚡ Performance Tips

1. **Database:** Add indexes on email, status, createdAt fields
2. **Pagination:** Implement when vendor list grows >100
3. **Caching:** Cache pending vendors list for 5 minutes
4. **Images:** Optimize document uploads in future versions

---

## 🚨 Common Errors & Solutions

| Problem | Solution |
|---------|----------|
| "Vendor not found" on approve | Check vendor ID in database |
| "Email already exists" | Check for duplicate emails |
| API returns 500 error | Check MongoDB connection |
| Table shows no data | Verify API is running, check cors headers |
| Buttons not responding | Check browser console for errors |

---

## 📚 Related Pages

- **Vendor Details Page:** `/vendor/request-details` (for "View Details" button)
- **Vendor Accepted Page:** `/vendor/details-accepted` (for approved vendors)
- **Vendor Rejected Page:** `/vendor/details-rejected` (for rejected vendors)

---

## 🔗 Integration Points

```
VendorCreate.js
    └─> POST /api/vendors
        └─> Vendor.js (model)
            └─> MongoDB

VendorRequest.js
    ├─> GET /api/vendors/pending
    ├─> PUT /api/vendors/{id} (Approve)
    └─> PUT /api/vendors/{id} (Reject)
        └─> Vendor.js (model)
            └─> MongoDB
```

---

## ✅ Implementation Checklist

- [x] Vendor MongoDB schema created
- [x] Vendor creation API endpoint (POST)
- [x] Vendor fetching API endpoint (GET pending)
- [x] Vendor update API endpoint (PUT)
- [x] Vendor delete API endpoint (DELETE)
- [x] VendorCreate registration form
- [x] VendorRequest admin display page
- [x] Blue theme styling
- [x] Responsive design
- [x] Error handling
- [x] Loading states
- [x] Modal confirmations
- [x] Toast notifications
- [x] Environment variable support
- [x] CORS headers configured

---

## 📞 Support

For detailed documentation, see: `VENDOR_REGISTRATION_AND_REQUEST_IMPLEMENTATION.md`

For questions about specific components, check the inline code comments in:
- VendorCreate.js
- VendorRequest.js
- Vendor.js (model)
- API route files
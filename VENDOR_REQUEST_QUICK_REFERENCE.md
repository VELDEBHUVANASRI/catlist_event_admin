# Vendor Details Module - Quick Reference Guide

## 📋 **Page Layout Overview**

```
┌─────────────────────────────────────────────────────────┐
│                    Page Header                          │
│  🏪 Vendor Details              [+ Create Vendor]      │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  Filter Section                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Login Period:                                   │   │
│  │ [All Time] [Week] [Month] [Year] [Custom 📅]   │   │
│  │                                                 │   │
│  │ [Start Date ▼] to [End Date ▼]  (if Custom)    │   │
│  ├─────────────────────────────────────────────────┤   │
│  │ Category: [All Categories ▼]                    │   │
│  │ Business Name: [Search input field...]          │   │
│  │                            [Reset Button]       │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│ Tabs:                                                   │
│  ✓ Accepted Vendors    │  Rejected Vendors            │
│  ──────────────────────────────────────────────────   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Accepted Vendors                                │   │
│  │ ┌──────┬──────────┬────────┬───────────┬─────┐  │   │
│  │ │ Biz  │ Category │ Email  │  Phone    │View │  │   │
│  │ ├──────┼──────────┼────────┼───────────┼─────┤  │   │
│  │ │ Name │  Badge   │ addr   │ Number    │Dtls │  │   │
│  │ ├──────┼──────────┼────────┼───────────┼─────┤  │   │
│  │ │ ...  │   ...    │  ...   │   ...     │ ... │  │   │
│  │ └──────┴──────────┴────────┴───────────┴─────┘  │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

---

## 🎯 **Key Features**

### 1️⃣ **Date Filtering**

| Option | Effect | Use Case |
|--------|--------|----------|
| **All Time** | Shows all vendors | Default view, see everything |
| **Week** | Last 7 days | Recently active vendors |
| **Month** | Last 30 days | Monthly activity check |
| **Year** | Last 365 days | Annual review |
| **Custom** | User-selected range | Specific period analysis |

### 2️⃣ **Category Filter**

Dropdown with options:
- **All Categories** (default)
- Catering
- Photography
- Decoration
- Entertainment
- Flowers

### 3️⃣ **Tab System**

| Tab | Shows | Contains |
|-----|-------|----------|
| **Accepted Vendors** | ✅ Approved vendors | BlueMoon Events, Perfect Photography, Elegant Decor |
| **Rejected Vendors** | ❌ Rejected vendors | Sound Wave Entertainment, Fresh Flowers Studio |

---

## 🔍 **Filter Combinations**

### Example Scenarios:

**Scenario 1:** Find all photographers who logged in this month
```
Login Period: Month
Category: Photography
Business Name: (leave empty)
→ Result: Perfect Photography
```

**Scenario 2:** Find vendors registered between specific dates
```
Login Period: Custom
Start Date: 2024-01-01
End Date: 2024-03-31
Category: All Categories
Business Name: (optional)
→ Result: Vendors matching date range
```

**Scenario 3:** Search for a specific vendor
```
Login Period: All Time
Category: All Categories
Business Name: BlueMoon
→ Result: BlueMoon Events
```

---

## ⚙️ **Button Actions**

### 🔵 Date Filter Buttons
- Click to activate date filter
- Active button shows blue gradient background
- Only one date filter active at a time
- Custom opens date picker inputs

### 🟢 Reset Button
- Clears ALL filters
- Resets to default view (All Time, All Categories, empty search)
- Useful for starting fresh

### 👁️ View Details Button
- Navigates to vendor's detail page
- Passes vendor data and status (accepted/rejected)
- Shows full vendor information and documents

### ➕ Create Vendor Button
- Navigates to vendor registration form
- Allows adding new vendor to system

### 📋 Tab Buttons
- Switch between Accepted and Rejected vendors
- Shows/hides relevant data
- Maintains filter settings

---

## 🎨 **Visual Indicators**

### Color Coding:
| Element | Color | Meaning |
|---------|-------|---------|
| Active Date Button | Blue Gradient | Currently selected filter |
| Active Tab | Blue | Currently viewing |
| Category Badge | Light Blue | Vendor category |
| Hover Row | Light Blue | Interactive feedback |
| Even Rows | #f8fbff | Visual separation |
| Odd Rows | White | Visual separation |

### Icons:
| Icon | Meaning |
|------|---------|
| 📅 | Calendar/Date picker |
| 🏪 | Store/Vendor |
| ➕ | Add/Create new |
| 👁️ | View details |

---

## 📊 **Sample Data**

### Accepted Vendors:
| Business Name | Category | Email | Phone | Last Login |
|---|---|---|---|---|
| BlueMoon Events | Catering | rahul@bluemoon.com | +91 9876543210 | 2 days ago |
| Perfect Photography | Photography | info@perfectphoto.com | +91 9123456789 | 5 days ago |
| Elegant Decor | Decoration | decor@elegant.com | +91 8765432109 | 30 days ago |

### Rejected Vendors:
| Business Name | Category | Email | Phone | Reason |
|---|---|---|---|---|
| Sound Wave Entertainment | Entertainment | sound@waveent.com | +91 7654321098 | Incomplete documentation |
| Fresh Flowers Studio | Flowers | flowers@freshstudio.com | +91 6543210987 | Failed compliance check |

---

## 🚀 **User Workflows**

### Workflow 1: Review New Vendors
```
1. Go to Vendor Details page
2. Select "Week" filter to see recent vendors
3. Click "View Details" on any vendor
4. Review their documents and information
5. Navigate back to list
```

### Workflow 2: Manage Rejected Vendors
```
1. Click on "Rejected Vendors" tab
2. Optionally filter by category
3. Click "View Details" on rejected vendor
4. See rejection reason
5. Decide on next action
```

### Workflow 3: Search for Specific Vendor
```
1. In Business Name field, type vendor name
2. Automatically filters as you type
3. Table updates in real-time
4. Click "View Details" when found
5. Click "Reset" to start over
```

### Workflow 4: Advanced Date Range Search
```
1. Click "Custom" date filter
2. Select Start Date (e.g., Jan 1, 2024)
3. Select End Date (e.g., Mar 31, 2024)
4. Select Category if needed
5. View filtered results
6. Click "Reset" to clear filters
```

---

## 💾 **Keyboard Shortcuts**

Currently not implemented, but could be added:
- `Ctrl + R` - Reset filters
- `Tab` - Navigate between filters
- `Enter` - Apply filter
- `Esc` - Close custom date picker

---

## 📱 **Responsive Behavior**

### Desktop (1024px+)
✅ Full layout
✅ All buttons visible
✅ All columns in table
✅ Date buttons in single row

### Tablet (768px - 1024px)
⚠️ Slightly compressed
⚠️ Date buttons may wrap
⚠️ All columns still visible
⚠️ Optimized padding

### Mobile (< 768px)
⚠️ Stacked layout
⚠️ Single column filters
⚠️ Date range fields stack vertically
⚠️ Touch-friendly button sizes

---

## 🔒 **Security Notes**

✅ Page is protected with ProtectedRoute
✅ Requires authentication to view
✅ Cannot be accessed without login
✅ Consistent with dashboard security model

---

## 🐛 **Troubleshooting**

### Issue: Filters not working
**Solution:** Click "Reset" button to clear filters and start fresh

### Issue: Custom date picker not showing
**Solution:** Make sure "Custom" date button is clicked first

### Issue: No vendors displayed
**Solution:** 
- Check if filters are too restrictive
- Try clicking "Reset" to view all vendors
- Verify you're on the correct tab (Accepted/Rejected)

### Issue: Cannot find a vendor
**Solution:**
- Use Business Name search field
- Check both tabs (vendor might be accepted or rejected)
- Use broader date range or "All Time" option

---

## 📞 **Contact & Support**

For issues or questions:
1. Check the troubleshooting section above
2. Reset filters and try again
3. Check browser console for errors (F12)
4. Contact system administrator

---

## 🎓 **Learning Path**

New to the Vendor Details module?

1. **Start here:** View all vendors (default view)
2. **Then try:** Filter by category (e.g., Catering)
3. **Next:** Filter by time (Week/Month/Year)
4. **Advanced:** Use custom date range
5. **Master:** Combine multiple filters effectively

---

**Last Updated:** 2024
**Version:** 2.0
**Status:** Ready to use ✅
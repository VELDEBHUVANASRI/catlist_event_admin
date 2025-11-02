# User Management Module - Quick Reference

## Navigation
```
Sidebar: User > User Management
   ↓
Main Page: /user (Active/Blocked Users Tabs)
   ├─ View Details → /user/details/:id
   └─ Create User → /user/create
```

---

## Pages at a Glance

### 1. User Management Main Page (`/user`)
**What You See:**
- Filters: Date (Week/Month/Year/Custom) + Email + Reset button
- 2 Tabs: Active Users | Blocked Users
- Table: Full Name | Email | Mobile | View Details/Unblock buttons
- Create User button (top-right)

**What You Can Do:**
- Filter users by date range or email
- View active or blocked users
- Click "View Details" to see full user info
- Unblock users with confirmation

---

### 2. User Details Page (`/user/details/:id`)
**What You See:**
- User profile card with avatar, name, contact info
- Order history (4 columns: ID, Service Type, Vendor, Amount, Date)
- Block User button (red, top-right)

**What You Can Do:**
- View complete user information
- Download order invoices
- Block user with confirmation modal
- Back to Users

---

### 3. User Registration Page (`/user/create`)
**What You See:**
- Form with 7 fields (Full Name, Email, Email OTP, Mobile, Mobile OTP, Password, Confirm Password)
- Verify buttons for email and mobile
- Sign Up button (blue)
- Back to Users button

**What You Can Do:**
- Fill registration form
- Verify email (simulates OTP sending)
- Verify mobile (simulates OTP sending)
- Create new user account
- Form validation with error messages

---

## Color Codes
- **Primary**: #4da6ff (Light Blue) - Buttons, headers, accents
- **Background**: #e6f3ff (Very Light Blue) - Page background
- **Text**: #003366 (Dark Blue) - Main text
- **Success**: #10b981 (Green) - Unblock button, verified status
- **Danger**: #ef4444 (Red) - Block button, errors

---

## Features Summary

| Feature | Location | Status |
|---------|----------|--------|
| Filter by Date | Main page | ✅ Week/Month/Year/Custom |
| Filter by Email | Main page | ✅ Text search |
| Active/Blocked Tabs | Main page | ✅ Working |
| View User Details | Details page | ✅ Full info + orders |
| Block User | Details page | ✅ Modal confirmation |
| Unblock User | Main page | ✅ Modal confirmation |
| Create User | Registration page | ✅ Full form validation |
| Responsive Design | All pages | ✅ Mobile/Tablet/Desktop |

---

## Mock Data Samples

**Active Users:** 5 records
- Rahul Sharma, Priya Singh, Arun Kumar, Neha Gupta, Vikas Patel

**Blocked Users:** 2 records
- Rajesh Verma, Anjali Mehta

**Orders per User:** 4 records
- Catering, Photography, Decoration, Music & Entertainment

---

## Testing Tips

1. **Filter Testing**: Try all date filters and email search
2. **Modal Testing**: Test block/unblock confirmations
3. **Form Testing**: Try submitting with empty/invalid fields
4. **Navigation**: Use back buttons to ensure flow works
5. **Responsive**: Test on mobile (480px), tablet (768px), desktop

---

## Key Files

```
src/pages/User/
├── User.js (Main page component)
├── User.css (Main page styling)
├── UserDetailsPage.js (Details component)
├── UserDetailsPage.css (Details styling)
├── UserRegistrationPage.js (Registration component)
└── UserRegistrationPage.css (Registration styling)

src/components/Layout/
└── Sidebar.js (Updated navigation path)

src/App.js (Updated routes)
```

---

## Integration Points

**Backend Needed:**
- User database with active/blocked status
- Authentication for block/unblock operations
- File upload for user avatars
- Order history API endpoint
- OTP verification service

**Frontend Ready:**
- All UI components
- Form validation
- Modal confirmations
- Responsive design
- Navigation structure
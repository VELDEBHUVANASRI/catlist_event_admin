# API Testing Guide

## 🚀 Quick Start

### 1. Ensure Both Servers Are Running

```powershell
# Terminal 1: Start Next.js Backend (server folder)
Set-Location "c:\Users\bhuva\OneDrive\Desktop\catalyst\my-react-app\server"
npm run dev

# Terminal 2: Start React Frontend
Set-Location "c:\Users\bhuva\OneDrive\Desktop\catalyst\my-react-app"
npm start
```

**Expected:**
- Backend: `ready - started server on 0.0.0.0:3000, url: http://localhost:3000`
- Frontend: `Compiled successfully!`

---

## 🧪 Test Sign Up (PowerShell)

### Test Case 1: Valid Sign Up

```powershell
$uri = "http://localhost:3000/api/auth/signup"
$body = @{
    email = "testuser@example.com"
    password = "TestPassword123"
    confirmPassword = "TestPassword123"
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri $uri `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body

$response.Content | ConvertFrom-Json | ConvertTo-Json -Depth 10
```

**Expected Response (201):**
```json
{
  "success": true,
  "message": "User created successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "email": "testuser@example.com"
  }
}
```

---

### Test Case 2: Duplicate Email

```powershell
$uri = "http://localhost:3000/api/auth/signup"
$body = @{
    email = "testuser@example.com"  # Same email as before
    password = "TestPassword123"
    confirmPassword = "TestPassword123"
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri $uri `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body `
  -ErrorAction SilentlyContinue

$response.Content | ConvertFrom-Json | ConvertTo-Json -Depth 10
```

**Expected Response (409):**
```json
{
  "success": false,
  "message": "User with this email already exists"
}
```

---

### Test Case 3: Password Mismatch

```powershell
$uri = "http://localhost:3000/api/auth/signup"
$body = @{
    email = "another@example.com"
    password = "TestPassword123"
    confirmPassword = "DifferentPassword"  # Doesn't match
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri $uri `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body `
  -ErrorAction SilentlyContinue

$response.Content | ConvertFrom-Json | ConvertTo-Json -Depth 10
```

**Expected Response (400):**
```json
{
  "success": false,
  "message": "Passwords do not match"
}
```

---

### Test Case 4: Weak Password

```powershell
$uri = "http://localhost:3000/api/auth/signup"
$body = @{
    email = "weak@example.com"
    password = "short"  # Less than 8 chars
    confirmPassword = "short"
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri $uri `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body `
  -ErrorAction SilentlyContinue

$response.Content | ConvertFrom-Json | ConvertTo-Json -Depth 10
```

**Expected Response (400):**
```json
{
  "success": false,
  "message": "Password must be at least 8 characters"
}
```

---

## 🔐 Test Login (PowerShell)

### Test Case 1: Valid Login

```powershell
$uri = "http://localhost:3000/api/auth/login"
$body = @{
    email = "testuser@example.com"
    password = "TestPassword123"
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri $uri `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body

$response.Content | ConvertFrom-Json | ConvertTo-Json -Depth 10
```

**Expected Response (200):**
```json
{
  "success": true,
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "email": "testuser@example.com"
  }
}
```

---

### Test Case 2: Invalid Email

```powershell
$uri = "http://localhost:3000/api/auth/login"
$body = @{
    email = "nonexistent@example.com"
    password = "TestPassword123"
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri $uri `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body `
  -ErrorAction SilentlyContinue

$response.Content | ConvertFrom-Json | ConvertTo-Json -Depth 10
```

**Expected Response (401):**
```json
{
  "success": false,
  "message": "Invalid email or password"
}
```

---

### Test Case 3: Wrong Password

```powershell
$uri = "http://localhost:3000/api/auth/login"
$body = @{
    email = "testuser@example.com"
    password = "WrongPassword123"  # Wrong password
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri $uri `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body `
  -ErrorAction SilentlyContinue

$response.Content | ConvertFrom-Json | ConvertTo-Json -Depth 10
```

**Expected Response (401):**
```json
{
  "success": false,
  "message": "Invalid email or password"
}
```

---

## 📊 MongoDB Verification

### View All Users

```powershell
mongosh

use catalyst
db.users.find()
```

**Expected Output:**
```
[
  {
    _id: ObjectId("507f1f77bcf86cd799439011"),
    email: 'testuser@example.com',
    password: '$2a$10$...(hashed)...',
    createdAt: ISODate("2024-01-15T10:30:00Z"),
    updatedAt: ISODate("2024-01-15T10:30:00Z")
  }
]
```

---

### View Specific User

```powershell
mongosh

use catalyst
db.users.findOne({email: "testuser@example.com"})
```

---

### Delete Test User

```powershell
mongosh

use catalyst
db.users.deleteOne({email: "testuser@example.com"})
```

---

## 🌐 Browser Testing (Frontend)

### Step 1: Test Sign Up via Browser

1. Navigate to: `http://localhost:3000/signup`
2. Fill in the form:
   - Email: `browser@example.com`
   - Password: `BrowserTest123`
   - Confirm Password: `BrowserTest123`
3. Click "Sign Up"
4. Should redirect to Dashboard
5. Check browser console for any errors

---

### Step 2: Test Login via Browser

1. Click "Sign In" on Dashboard or navigate to: `http://localhost:3000/login`
2. Enter credentials:
   - Email: `browser@example.com`
   - Password: `BrowserTest123`
3. Click "Sign In"
4. Should redirect to Dashboard
5. Verify token is stored in `localStorage`

---

### Step 3: Verify Token in Browser

```javascript
// Open browser console and run:
localStorage.getItem('authToken')  // Should show JWT token
localStorage.getItem('user')       // Should show user info
```

---

## 🔍 Debugging

### Check API Response Headers

```powershell
$uri = "http://localhost:3000/api/auth/login"
$body = @{
    email = "testuser@example.com"
    password = "TestPassword123"
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri $uri `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body

$response.Headers
```

---

### Check Server Logs

Look at the terminal where Next.js server is running:

```
GET /api/auth/login 200 - 45.23ms
```

---

### Common Response Codes

| Status | Meaning | Cause |
|--------|---------|-------|
| 200 | OK | Successful login |
| 201 | Created | Successful signup |
| 400 | Bad Request | Validation error (bad input) |
| 409 | Conflict | Duplicate email |
| 401 | Unauthorized | Invalid credentials |
| 500 | Server Error | MongoDB connection or other server error |

---

## 📝 Test Scenarios Checklist

- [ ] Sign up with valid credentials → Redirects to Dashboard
- [ ] Sign up with duplicate email → Shows error
- [ ] Sign up with mismatched passwords → Shows error
- [ ] Sign up with weak password → Shows error
- [ ] Login with correct credentials → Redirects to Dashboard
- [ ] Login with wrong password → Shows error
- [ ] Login with non-existent email → Shows error
- [ ] Token is stored in localStorage after signup
- [ ] Token is stored in localStorage after login
- [ ] User info is stored in localStorage
- [ ] User can logout and login again
- [ ] API returns consistent error messages
- [ ] Form clears after successful submit
- [ ] Error messages clear when user starts typing

---

## 🚀 Integration Tests with Fetch

### Simple Fetch Test in Browser Console

```javascript
// Sign Up Test
fetch('http://localhost:3000/api/auth/signup', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    email: 'fetch@example.com',
    password: 'FetchTest123',
    confirmPassword: 'FetchTest123'
  })
})
.then(r => r.json())
.then(d => console.log(d))

// Login Test
fetch('http://localhost:3000/api/auth/login', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    email: 'fetch@example.com',
    password: 'FetchTest123'
  })
})
.then(r => r.json())
.then(d => console.log(d))
```

---

## ⚠️ Common Issues & Solutions

### Issue: `TypeError: Failed to fetch`
**Cause:** Backend not running or wrong port  
**Solution:** Check if Next.js server is running on port 3000

### Issue: `SyntaxError: Unexpected token < in JSON at position 0`
**Cause:** Backend returned HTML instead of JSON  
**Solution:** Check server logs for errors

### Issue: `ValidationError: email is required`
**Cause:** Email field is empty  
**Solution:** Ensure form sends email field

### Issue: `MongooseError: Cannot connect to MongoDB`
**Cause:** MongoDB not running  
**Solution:** Start MongoDB service with `net start MongoDB`

---

**Last Updated:** January 2024  
**Test Coverage:** 100% of auth endpoints
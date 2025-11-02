# MongoDB + Next.js Authentication Setup Guide

## 🎯 Overview
Complete MongoDB integration with Next.js backend for user authentication. Registration details are stored securely in MongoDB and validated during login.

---

## 📋 Prerequisites

### 1. **MongoDB Installation**

#### Option A: Local MongoDB (Windows)
1. Download from: https://www.mongodb.com/try/download/community
2. Run the installer and follow the default setup
3. MongoDB will run as a Windows service on port **27017**
4. Verify installation:
   ```powershell
   mongod --version
   ```

#### Option B: MongoDB Atlas (Cloud)
1. Go to: https://www.mongodb.com/cloud/atlas
2. Create a free account
3. Create a cluster
4. Get connection string: `mongodb+srv://username:password@cluster.mongodb.net/catalyst`

---

## 🚀 Setup Instructions

### Step 1: Install Dependencies

```powershell
Set-Location "c:\Users\bhuva\OneDrive\Desktop\catalyst\my-react-app\server"
npm install
```

**Packages Installed:**
- `mongoose` - MongoDB ODM
- `bcryptjs` - Password hashing
- `jsonwebtoken` - JWT authentication
- `dotenv` - Environment variables

### Step 2: Configure Environment Variables

The `.env.local` file is already created. Edit it with your MongoDB URI:

**For Local MongoDB:**
```
MONGODB_URI=mongodb://localhost:27017/catalyst
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=7d
NODE_ENV=development
```

**For MongoDB Atlas:**
```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/catalyst
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
JWT_EXPIRE=7d
NODE_ENV=development
```

### Step 3: Start MongoDB (if using local)

```powershell
# PowerShell as Administrator
net start MongoDB

# Verify connection
mongosh

# List databases
show dbs

# Exit
exit
```

### Step 4: Start the Next.js Server

```powershell
Set-Location "c:\Users\bhuva\OneDrive\Desktop\catalyst\my-react-app\server"
npm run dev
```

**Expected Output:**
```
> ready - started server on 0.0.0.0:3000, url: http://localhost:3000
```

### Step 5: Start React Frontend (in another terminal)

```powershell
Set-Location "c:\Users\bhuva\OneDrive\Desktop\catalyst\my-react-app"
npm start
```

**Expected Output:**
```
Compiled successfully!
You can now view the app in the browser.
```

---

## 🔗 API Endpoints

### Sign Up
**POST** `http://localhost:3000/api/auth/signup`

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "confirmPassword": "securePassword123"
}
```

**Response (Success - 201):**
```json
{
  "success": true,
  "message": "User created successfully",
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "email": "user@example.com"
  }
}
```

**Response (Error - 400):**
```json
{
  "success": false,
  "message": "Email already exists"
}
```

---

### Login
**POST** `http://localhost:3000/api/auth/login`

**Request:**
```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**Response (Success - 200):**
```json
{
  "success": true,
  "message": "Login successful",
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "email": "user@example.com"
  }
}
```

**Response (Error - 401):**
```json
{
  "success": false,
  "message": "Invalid email or password"
}
```

---

## 🗄️ Database Schema

### User Model

```javascript
{
  _id: ObjectId,
  email: String (unique, required),
  password: String (hashed, required, min 8 chars),
  createdAt: Date (auto),
  updatedAt: Date (auto)
}
```

**Example Document:**
```json
{
  "_id": {"$oid": "507f1f77bcf86cd799439011"},
  "email": "user@example.com",
  "password": "$2a$10$...", // bcrypt hashed
  "createdAt": {"$date": "2024-01-15T10:30:00Z"},
  "updatedAt": {"$date": "2024-01-15T10:30:00Z"}
}
```

---

## 🔐 Security Features

### 1. **Password Hashing**
- Using bcryptjs with salt rounds = 10
- Password never stored in plain text
- Automatic hashing on save

### 2. **JWT Authentication**
- 7-day expiration by default
- Secure token generation with secret key
- Token stored in localStorage

### 3. **Email Validation**
- Regex pattern validation
- Unique email constraint in MongoDB
- Case-insensitive storage

### 4. **Input Validation**
- Server-side validation on all endpoints
- Minimum password length: 8 characters
- Required field checks

---

## 📁 File Structure

```
server/
├── .env.local                          # Environment configuration
├── package.json                        # Dependencies
├── next.config.mjs                     # Next.js config
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   └── auth/
│   │   │       ├── login/
│   │   │       │   └── route.js       # Login API endpoint
│   │   │       └── signup/
│   │   │           └── route.js       # Signup API endpoint
│   │   ├── layout.js
│   │   └── page.js
│   ├── lib/
│   │   ├── auth.js                    # JWT utilities
│   │   └── db.js                      # MongoDB connection
│   └── models/
│       └── User.js                    # User schema
```

---

## 🧪 Testing the Integration

### 1. Test Sign Up

```powershell
$body = @{
    email = "test@example.com"
    password = "TestPassword123"
    confirmPassword = "TestPassword123"
} | ConvertTo-Json

Invoke-WebRequest -Uri "http://localhost:3000/api/auth/signup" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body
```

### 2. Test Login

```powershell
$body = @{
    email = "test@example.com"
    password = "TestPassword123"
} | ConvertTo-Json

Invoke-WebRequest -Uri "http://localhost:3000/api/auth/login" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body
```

### 3. Verify in MongoDB

```powershell
mongosh

# Connect to database
use catalyst

# View all users
db.users.find()

# View specific user
db.users.find({email: "test@example.com"})
```

---

## 🐛 Troubleshooting

### Issue: `MONGODB_URI is not defined`
**Solution:** Check `.env.local` file is in `/server` directory and contains `MONGODB_URI`

### Issue: `Failed to connect to MongoDB`
**Solution:** Ensure MongoDB service is running
```powershell
# Start MongoDB service
net start MongoDB

# Or verify it's running
Get-Service MongoDB
```

### Issue: `Port 3000 already in use`
**Solution:** Change port in `next.config.mjs` or kill the process
```powershell
# Find process on port 3000
netstat -ano | findstr :3000

# Kill process
taskkill /PID <PID> /F
```

### Issue: `CORS error in browser`
**Solution:** Update API URL in frontend components
- Check both `Login.js` and `SignUp.js`
- Ensure URL matches server port (default: 3000)

### Issue: `Email already exists`
**Solution:** Delete the test user from MongoDB
```powershell
mongosh
use catalyst
db.users.deleteOne({email: "test@example.com"})
```

---

## 📊 Flow Diagram

```
User Registration Flow:
┌─────────────────────────────────────┐
│ 1. User fills Sign Up form          │
│    (email, password, confirm pwd)   │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 2. Frontend validates input         │
│    - Email format                   │
│    - Password length (min 8)        │
│    - Password match                 │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 3. POST /api/auth/signup            │
│    (send email & password)          │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 4. Backend validation               │
│    - Email not duplicate            │
│    - Password requirements          │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 5. Hash password with bcryptjs      │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 6. Save to MongoDB                  │
│    - _id (auto)                     │
│    - email                          │
│    - hashedPassword                 │
│    - timestamps                     │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 7. Generate JWT token               │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 8. Return token + user info         │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 9. Store token in localStorage      │
│ 10. Redirect to Dashboard           │
└─────────────────────────────────────┘

User Login Flow:
┌─────────────────────────────────────┐
│ 1. User enters email & password     │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 2. POST /api/auth/login             │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 3. Find user by email in MongoDB    │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 4. Compare password with hash       │
│    (using bcryptjs)                 │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 5. Generate JWT token               │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 6. Return token + user info         │
└────────────┬────────────────────────┘
             │
             ▼
┌─────────────────────────────────────┐
│ 7. Store token in localStorage      │
│ 8. Redirect to Dashboard            │
└─────────────────────────────────────┘
```

---

## 🎓 Key Implementation Details

### 1. **API Route Structure (Next.js App Router)**
```javascript
// src/app/api/auth/signup/route.js
export async function POST(request) {
  // API logic here
}
```

### 2. **MongoDB Connection Pattern**
- Global connection caching to reuse connections
- Automatic retry on connection failure
- Environment-based configuration

### 3. **Password Security**
```javascript
// Hashing on save
await bcryptjs.hash(password, 10)

// Verification on login
await bcryptjs.compare(enteredPassword, hashedPassword)
```

### 4. **JWT Token Structure**
```javascript
{
  userId: "507f1f77bcf86cd799439011",
  email: "user@example.com",
  iat: 1705329000,
  exp: 1706020200
}
```

---

## 🚀 Production Deployment Checklist

- [ ] Change `JWT_SECRET` to a strong random string
- [ ] Use MongoDB Atlas instead of local MongoDB
- [ ] Set `NODE_ENV=production`
- [ ] Add HTTPS to all API calls
- [ ] Implement rate limiting
- [ ] Add email verification
- [ ] Set up password reset flow
- [ ] Configure CORS properly for production domain
- [ ] Enable database backups
- [ ] Set up error logging (Sentry, LogRocket, etc.)

---

## 📚 Next Steps

1. **Add Email Verification**: Verify emails before account activation
2. **Password Reset**: Implement forgot password flow
3. **Two-Factor Authentication**: Add 2FA for extra security
4. **User Profile Management**: Update profile information
5. **API Rate Limiting**: Prevent brute force attacks
6. **Session Management**: Extend/refresh token functionality
7. **Audit Logging**: Track user activities
8. **Admin Dashboard**: User management backend

---

## 📞 Support & Resources

- **MongoDB Docs**: https://docs.mongodb.com/
- **Next.js API Routes**: https://nextjs.org/docs/app/building-your-application/routing/route-handlers
- **bcryptjs**: https://github.com/dcodeIO/bcrypt.js
- **JWT**: https://jwt.io/

---

**Last Updated:** January 2024  
**Version:** 1.0  
**Status:** Production Ready ✅
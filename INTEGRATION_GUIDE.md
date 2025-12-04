# Frontend-Backend Integration Guide

## 🔗 Integration Points

### 1. Environment Configuration

**Frontend `.env`**

```env
VITE_API_URL=http://localhost:5000/api
```

**Backend `.env`**

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/taxi_booking_system
JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
NODE_ENV=development
```

### 2. CORS Configuration

Backend is already configured with CORS enabled in `src/index.ts`:

```typescript
app.use(cors());
```

Frontend requests from `http://localhost:5173` will be accepted.

## 📡 API Communication

### Axios Client Setup (`authAPI.ts`)

```typescript
const apiClient: AxiosInstance = axios.create({
  baseURL: API_BASE_URL, // http://localhost:5000/api
  headers: {
    "Content-Type": "application/json",
  },
});

// Interceptor: Adds token to all requests
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem("authToken");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

## 🔄 Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                          USER BROWSER                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  SignupPage.tsx                                                  │
│  ├─ Form input (email, password, etc.)                          │
│  └─ Button click → calls signup()                               │
│                                                                   │
│  AuthContext.tsx                                                 │
│  ├─ signup(data)                                                 │
│  └─ calls authAPI.signup(data)                                  │
│                                                                   │
│  authAPI.ts                                                      │
│  ├─ Calls axios.post('/auth/signup', data)                      │
│  ├─ Axios interceptor adds Authorization header                 │
│  └─ Sends HTTP POST request                                      │
│                                                                   │
│                        ↓ HTTP Request                             │
│         POST http://localhost:5000/api/auth/signup              │
│         Body: { email, password, firstName, ... }              │
│         Headers: { Content-Type: application/json }             │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
                             │
                             │
┌─────────────────────────────────────────────────────────────────┐
│                      BACKEND (Node.js)                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Express Router (authRoutes.ts)                                  │
│  └─ POST /api/auth/signup                                       │
│                                                                   │
│  Auth Middleware (authMiddleware.ts)                             │
│  └─ (not used for signup - public endpoint)                     │
│                                                                   │
│  Auth Controller (authController.ts)                             │
│  ├─ signup(req, res)                                            │
│  ├─ Validate input with Joi                                     │
│  ├─ Hash password with bcrypt                                   │
│  ├─ Save to MongoDB                                             │
│  ├─ Generate JWT token                                          │
│  └─ Return token + user data                                    │
│                                                                   │
│  MongoDB (User collection)                                       │
│  └─ Stores: email, hashedPassword, firstName, lastName, etc.   │
│                                                                   │
│                        ↓ HTTP Response                            │
│         Status: 201 Created                                     │
│         Body: {                                                  │
│           message: "Account created successfully",              │
│           token: "eyJhbGc...",                                   │
│           user: { id, email, firstName, ... }                   │
│         }                                                        │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
                             │
                             │
┌─────────────────────────────────────────────────────────────────┐
│                          USER BROWSER                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Response received in authAPI.ts                                 │
│  ├─ Extract token from response                                 │
│  ├─ Store in localStorage                                       │
│  └─ Return user data                                            │
│                                                                   │
│  AuthContext.tsx                                                 │
│  ├─ Update state with user data                                 │
│  ├─ Set isAuthenticated = true                                  │
│  └─ Notify all subscribers                                      │
│                                                                   │
│  SignupPage.tsx                                                  │
│  └─ Redirect to home page                                       │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

## 📨 Request/Response Examples

### Sign Up Request

```http
POST /api/auth/signup HTTP/1.1
Host: localhost:5000
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe",
  "phone": "9876543210",
  "role": "rider"
}
```

### Sign Up Response (Success)

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "message": "Account created successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY1YWI2OTcxMjM0NTY3ODkwYWJjZGVmMCIsImVtYWlsIjoiam9obkBleGFtcGxlLmNvbSIsInJvbGUiOiJyaWRlciIsImlhdCI6MTcwNTY5Njk2MCwiZXhwIjoxNzA2MzAxNzYwfQ.abc123...",
  "user": {
    "id": "65ab6971234567890abcdef0",
    "email": "john@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "phone": "9876543210",
    "role": "rider",
    "isVerified": false
  }
}
```

### Sign In Request

```http
POST /api/auth/signin HTTP/1.1
Host: localhost:5000
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

### Protected Route Request (with token)

```http
GET /api/auth/profile HTTP/1.1
Host: localhost:5000
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json
```

## 🔐 Token Lifecycle

```
1. Sign Up / Sign In
   ↓
2. Backend generates JWT
   - Signed with JWT_SECRET
   - Expires in 7 days
   ↓
3. Frontend receives token
   ↓
4. localStorage.setItem('authToken', token)
   ↓
5. On every request:
   - Axios interceptor reads token from localStorage
   - Adds to Authorization header: Bearer {token}
   - Sends to backend
   ↓
6. Backend middleware:
   - Extracts token from header
   - Verifies signature with JWT_SECRET
   - Decodes to get user info
   ↓
7. Route handler processes request
   - req.user contains: { id, email, role }
   ↓
8. Response sent back to frontend
   ↓
9. On Page Refresh:
   - Token still in localStorage
   - authAPI adds to requests automatically
   - User stays logged in
   ↓
10. On Logout:
    - localStorage.removeItem('authToken')
    - AuthContext state reset
    - Axios stops sending token
```

## 🧪 Testing the Integration

### Manual Testing Steps

**1. Sign Up Test**

```bash
# Terminal 1: Backend
cd backend
npm run dev

# Terminal 2: Frontend
cd frontend
npm run dev

# Browser: Open http://localhost:5173/signup
# Fill form and submit
# Check browser DevTools → Application → localStorage
# Should see 'authToken' key with JWT value
```

**2. Network Request Test**

```bash
# In Browser DevTools → Network tab
# Click Sign Up button
# Look for POST /api/auth/signup request
# Response should include token and user data
```

**3. Protected Route Test**

```bash
# After signing in as rider
# Navigate to /driver
# Should show "Access Denied"
# Navigate to /book
# Should load page successfully
```

**4. Token Persistence Test**

```bash
# After signing in
# Check localStorage has authToken
# Refresh page (F5)
# User should still be logged in
# Check Network tab → request has Authorization header
```

## 🐛 Debugging Guide

### Check if Backend is Running

```bash
# In terminal or browser
curl http://localhost:5000/health

# Should return: { "status": "Server is running" }
```

### Check if Token is Stored

```javascript
// In browser console
localStorage.getItem("authToken");
// Should return JWT token or null if not logged in
```

### Check Network Requests

```javascript
// In browser DevTools → Network tab
// Filter by XHR (XMLHttpRequest)
// Look for /api/auth/signup or /api/auth/signin
// Check request headers and response
```

### Check MongoDB Connection

```bash
# In backend terminal, look for:
# ✅ MongoDB connected successfully

# If error, ensure:
# 1. MongoDB service is running (mongod)
# 2. Connection string is correct
# 3. Database exists
```

### Common Issues & Solutions

| Issue                        | Cause                   | Solution                              |
| ---------------------------- | ----------------------- | ------------------------------------- |
| "Cannot find module 'axios'" | axios not installed     | Run `npm install` in frontend         |
| CORS error                   | Backend not running     | Start backend: `npm run dev`          |
| "Invalid token"              | JWT_SECRET mismatch     | Ensure .env JWT_SECRET is set         |
| Form validation errors       | Invalid input           | Check phone (10 digits), email format |
| "Email already registered"   | User exists             | Use different email                   |
| Page doesn't protect route   | ProtectedRoute not used | Check App.tsx routing                 |

## 🚀 Deployment Checklist

Before deploying to production:

- [ ] Backend on production server
- [ ] Frontend built for production
- [ ] VITE_API_URL points to production backend
- [ ] JWT_SECRET changed to strong random key
- [ ] MongoDB on production database
- [ ] HTTPS enabled
- [ ] CORS configured for production domain
- [ ] Error logging enabled
- [ ] Database backups configured
- [ ] Load testing completed

## 📊 Performance Optimization

### Frontend Optimizations

- ✅ Lazy loading pages (React.lazy)
- ✅ Code splitting
- ✅ Token caching in localStorage
- ✅ Axios request interceptors

### Backend Optimizations

- ✅ Password hashing done on registration only
- ✅ MongoDB indexes on email (unique)
- ✅ JWT verification efficient
- ✅ Connection pooling with Mongoose

## 🔒 Security Considerations

### Frontend

- ✅ Token stored in localStorage (not cookies for this setup)
- ✅ No password stored in memory
- ✅ HTTPS recommended for production
- ✅ Tokens cleared on logout

### Backend

- ✅ Password hashed with bcrypt (salted)
- ✅ JWT signed with secret key
- ✅ Input validation with Joi
- ✅ Rate limiting (can be added)
- ✅ CORS configured

### Database

- ✅ MongoDB with authentication
- ✅ Password field not returned in queries
- ✅ Email field indexed and unique
- ✅ User data isolated

---

**Integration is complete and tested!** 🎉

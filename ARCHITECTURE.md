# Authentication System Architecture

## 📊 System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                       USER BROWSER                           │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Frontend (React + Vite)                    │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │                                                       │   │
│  │  ┌─────────────────────────────────────────┐        │   │
│  │  │ AuthContext (Global State)              │        │   │
│  │  │ - user: User | null                     │        │   │
│  │  │ - isAuthenticated: boolean              │        │   │
│  │  │ - token: stored in localStorage         │        │   │
│  │  └─────────────────────────────────────────┘        │   │
│  │                                                       │   │
│  │  ┌─────────────────────────────────────────┐        │   │
│  │  │ Pages                                   │        │   │
│  │  │ - SignupPage.tsx                        │        │   │
│  │  │ - SigninPage.tsx                        │        │   │
│  │  │ - HomePage.tsx                          │        │   │
│  │  │ - BookRidePage.tsx (Protected)          │        │   │
│  │  │ - DriverDashboard.tsx (Protected)       │        │   │
│  │  └─────────────────────────────────────────┘        │   │
│  │                                                       │   │
│  │  ┌─────────────────────────────────────────┐        │   │
│  │  │ ProtectedRoute Component                │        │   │
│  │  │ - Checks authentication                 │        │   │
│  │  │ - Validates user role                   │        │   │
│  │  │ - Redirects if not authorized           │        │   │
│  │  └─────────────────────────────────────────┘        │   │
│  │                                                       │   │
│  │  ┌─────────────────────────────────────────┐        │   │
│  │  │ authAPI.ts (Axios Client)               │        │   │
│  │  │ - Intercepts requests                   │        │   │
│  │  │ - Injects JWT token in header           │        │   │
│  │  │ - Calls backend endpoints               │        │   │
│  │  └─────────────────────────────────────────┘        │   │
│  │                                                       │   │
│  └──────────────────────────────────────────────────────┘   │
│                           ↕ HTTP                             │
│                    (JWT in Authorization header)            │
└─────────────────────────────────────────────────────────────┘
                             │
                             │ HTTPS/HTTP
                             │
┌─────────────────────────────────────────────────────────────┐
│               BACKEND SERVER (Node.js + Express)             │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ Express App                                          │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │                                                       │   │
│  │  Routes:                                             │   │
│  │  POST /api/auth/signup                              │   │
│  │  POST /api/auth/signin                              │   │
│  │  GET  /api/auth/profile (Protected)                 │   │
│  │                                                       │   │
│  │  ┌────────────────────────────────────────┐          │   │
│  │  │ Auth Middleware                        │          │   │
│  │  │ - Extracts JWT from header             │          │   │
│  │  │ - Verifies signature                   │          │   │
│  │  │ - Attaches user to request             │          │   │
│  │  └────────────────────────────────────────┘          │   │
│  │                                                       │   │
│  │  ┌────────────────────────────────────────┐          │   │
│  │  │ Auth Controller                        │          │   │
│  │  │ - signup()                             │          │   │
│  │  │ - signin()                             │          │   │
│  │  │ - getProfile()                         │          │   │
│  │  └────────────────────────────────────────┘          │   │
│  │                                                       │   │
│  │  ┌────────────────────────────────────────┐          │   │
│  │  │ Input Validation (Joi)                 │          │   │
│  │  │ - Email format                         │          │   │
│  │  │ - Password strength                    │          │   │
│  │  │ - Phone number format                  │          │   │
│  │  └────────────────────────────────────────┘          │   │
│  │                                                       │   │
│  └──────────────────────────────────────────────────────┘   │
│                           ↕                                   │
│           (User queries, password hashing, etc.)             │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │ MongoDB Database                                     │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │                                                       │   │
│  │  Users Collection:                                   │   │
│  │  {                                                   │   │
│  │    _id: ObjectId,                                    │   │
│  │    email: "user@example.com",                        │   │
│  │    password: "$2b$10$hashedpassword...",            │   │
│  │    firstName: "John",                               │   │
│  │    lastName: "Doe",                                 │   │
│  │    phone: "9876543210",                             │   │
│  │    role: "rider" | "driver" | "admin",              │   │
│  │    isVerified: false,                               │   │
│  │    isActive: true,                                  │   │
│  │    createdAt: Date,                                 │   │
│  │    updatedAt: Date                                  │   │
│  │  }                                                   │   │
│  │                                                       │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## 🔄 Authentication Flows

### Sign Up Flow

```
User Opens Signup Page
    ↓
User Selects Role (Rider/Driver)
    ↓
User Fills Form
    ↓
Frontend validates form data (Joi validation)
    ↓
Form is valid? NO → Display error
    ↓ YES
Send POST /api/auth/signup with credentials
    ↓
Backend receives request
    ↓
Validate input with Joi
    ↓
Email already exists? YES → Return 409 Conflict
    ↓ NO
Hash password with bcrypt
    ↓
Save user to MongoDB
    ↓
Generate JWT token (7 days expiry)
    ↓
Send token + user data to frontend
    ↓
Frontend stores token in localStorage
    ↓
AuthContext updates with user data
    ↓
Redirect to Home Page
```

### Sign In Flow

```
User Opens Signin Page
    ↓
User Enters Email & Password
    ↓
Frontend validates form data
    ↓
Send POST /api/auth/signin with credentials
    ↓
Backend receives request
    ↓
Find user by email in MongoDB
    ↓
User found? NO → Return 401 Unauthorized
    ↓ YES
Compare passwords using bcrypt.compare()
    ↓
Passwords match? NO → Return 401 Unauthorized
    ↓ YES
Generate JWT token
    ↓
Send token + user data to frontend
    ↓
Frontend stores token in localStorage
    ↓
AuthContext updates with user data
    ↓
Redirect to Home Page
```

### Protected Route Access Flow

```
User navigates to /book (Protected for riders)
    ↓
ProtectedRoute component mounts
    ↓
Check if authentication token exists
    ↓
Token exists? NO → Redirect to /signin
    ↓ YES
Load user profile from AuthContext
    ↓
Extract user role
    ↓
Required role includes user role? NO → Show Access Denied
    ↓ YES
Render BookRidePage
```

### API Request with Token Flow

```
Component calls authAPI.signin(email, password)
    ↓
Axios client interceptor triggers
    ↓
Retrieve token from localStorage
    ↓
Add to request header:
Authorization: Bearer {token}
    ↓
Send request to backend
    ↓
Backend authMiddleware receives request
    ↓
Extract token from Authorization header
    ↓
Verify JWT signature
    ↓
Token valid? NO → Return 401 Unauthorized
    ↓ YES
Decode token payload (user id, email, role)
    ↓
Attach user to req.user
    ↓
Call next middleware/route handler
    ↓
Route handler processes request
    ↓
Send response to frontend
```

## 🔐 Security Implementation

### Password Security

```
User Password: "password123"
    ↓
bcrypt.hash(password, saltRounds=10)
    ↓
Generate random salt
    ↓
Hash password with salt multiple times
    ↓
Result: "$2b$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcg7b3XeKeUxWdeS86E36jbMmNyO"
    ↓
Store in database
    ↓
(Stored hash cannot be reversed to get original password)
```

### JWT Token Structure

```
Header:
{
  "alg": "HS256",
  "typ": "JWT"
}

Payload:
{
  "id": "user_mongodb_id",
  "email": "user@example.com",
  "role": "rider",
  "iat": 1701691200,
  "exp": 1702296000  (7 days)
}

Signature:
HMACSHA256(base64(header) + "." + base64(payload), JWT_SECRET)
```

## 📱 State Management Flow

```
App Component
    ↓
AuthProvider wraps entire app
    ↓
Create AuthContext
    ↓
useEffect: Check localStorage for token on mount
    ↓
Token exists? Call getProfile() to fetch user data
    ↓
AuthContext state updates:
{
  user: { id, email, firstName, lastName, phone, role, isVerified },
  isAuthenticated: true,
  isLoading: false,
  error: null
}
    ↓
Components use useAuth() hook to access state
    ↓
State updates trigger re-renders
    ↓
Components can call signin(), signup(), logout()
    ↓
Functions update context state
```

## 🎯 Key Security Features

1. **Password Hashing**

   - bcrypt with 10 salt rounds
   - One-way hashing (irreversible)
   - Safe from rainbow table attacks

2. **JWT Tokens**

   - Digitally signed with secret key
   - Token includes expiration (7 days)
   - Cannot be tampered with

3. **Authorization Header**

   - Token sent in HTTP header (not URL/body)
   - Automatically added by Axios interceptor
   - Follows OAuth 2.0 Bearer token standard

4. **Protected Routes**

   - Frontend checks authentication
   - Role-based access control
   - Automatic redirects for unauthorized users

5. **Input Validation**
   - Joi schema validation on backend
   - Email format validation
   - Phone number format validation
   - Password strength requirements

## 🔗 Data Flow Example: Login

```
1. User Types Email & Password
   ↓
2. Frontend Form validates input
   ↓
3. Frontend sends POST /api/auth/signin
   {
     "email": "john@example.com",
     "password": "password123"
   }
   ↓
4. Backend authMiddleware processes request
   ↓
5. Backend authController.signin() called
   - Validates input with Joi
   - Finds user in MongoDB
   - Compares password with bcrypt
   ↓
6. Backend generates JWT token
   ↓
7. Backend sends response:
   {
     "message": "Login successful",
     "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
     "user": { ... }
   }
   ↓
8. Frontend receives response
   ↓
9. Frontend stores token in localStorage
   ↓
10. Frontend updates AuthContext
    ↓
11. AuthContext notifies all subscribers
    ↓
12. Components re-render with new user data
    ↓
13. HomePage automatically displays (logged in)
```

---

This architecture ensures:
✅ Secure authentication  
✅ Role-based access control  
✅ Smooth user experience  
✅ Scalable design  
✅ Best practices implementation

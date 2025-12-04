# 🚀 Quick Start Guide - Taxi Booking System

## Getting Started

### Backend Setup

1. **Navigate to backend folder**

   ```bash
   cd backend
   npm install
   ```

2. **Create `.env` file** (copy from `.env.example`)

   ```bash
   cp .env.example .env
   ```

3. **Update `.env` with your settings**

   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/taxi_booking_system
   JWT_SECRET=your_super_secret_jwt_key_change_this_in_production
   NODE_ENV=development
   ```

4. **Start MongoDB** (if not running)

   ```bash
   # On Windows with MongoDB installed
   mongod

   # Or use MongoDB Atlas cloud service
   ```

5. **Start backend server**

   ```bash
   npm run dev
   ```

   Server will run on: `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend folder**

   ```bash
   cd frontend
   npm install
   ```

2. **Create `.env` file** (already created with API URL)

   ```env
   VITE_API_URL=http://localhost:5000/api
   ```

3. **Start frontend development server**

   ```bash
   npm run dev
   ```

   Frontend will run on: `http://localhost:5173`

## 🧪 Testing the Authentication

### Test Sign Up

1. Go to `http://localhost:5173/signup`
2. Select "Rider" or "Driver" role
3. Fill in the form:
   - First Name: John
   - Last Name: Doe
   - Email: john@example.com
   - Phone: 9876543210 (10 digits)
   - Password: password123
4. Click "Sign Up as Rider/Driver"

### Test Sign In

1. Go to `http://localhost:5173/signin`
2. Enter credentials:
   - Email: john@example.com
   - Password: password123
3. Click "Sign In"
4. You should be redirected to home page

### Test Protected Routes

1. After signing in as a **Rider**:

   - `/book` should work (Book a Ride page)
   - `/driver` should show "Access Denied"

2. After signing in as a **Driver**:
   - `/driver` should work (Driver Dashboard)
   - `/book` should show "Access Denied"

## 📁 Project Structure

```
Taxi Booking System/
├── backend/                          # Node.js/Express backend
│   ├── src/
│   │   ├── config/database.ts        # MongoDB connection
│   │   ├── controllers/
│   │   │   └── authController.ts     # Auth logic
│   │   ├── models/User.ts            # User schema
│   │   ├── middleware/
│   │   │   └── authMiddleware.ts     # JWT verification
│   │   ├── routes/authRoutes.ts      # Auth endpoints
│   │   └── index.ts                  # Server entry point
│   ├── .env.example
│   └── package.json
│
└── frontend/                         # React/Vite frontend
    ├── src/
    │   ├── context/AuthContext.tsx   # Auth state management
    │   ├── lib/authAPI.ts            # API calls
    │   ├── pages/
    │   │   ├── SigninPage.tsx        # Login page
    │   │   ├── SignupPage.tsx        # Registration page
    │   │   └── ...other pages
    │   ├── components/
    │   │   ├── ProtectedRoute.tsx    # Route protection
    │   │   └── ...other components
    │   ├── hooks/useAuthUser.ts      # Auth hook
    │   └── App.tsx                   # Routes & providers
    ├── .env                          # API configuration
    └── package.json
```

## 🔑 Key Files & What They Do

| File                                         | Purpose                                   |
| -------------------------------------------- | ----------------------------------------- |
| `backend/src/models/User.ts`                 | MongoDB user schema with password hashing |
| `backend/src/controllers/authController.ts`  | Signup/signin business logic              |
| `backend/src/middleware/authMiddleware.ts`   | JWT token verification                    |
| `frontend/src/context/AuthContext.tsx`       | Global auth state management              |
| `frontend/src/lib/authAPI.ts`                | API calls to backend                      |
| `frontend/src/pages/SigninPage.tsx`          | Login UI                                  |
| `frontend/src/pages/SignupPage.tsx`          | Registration UI                           |
| `frontend/src/components/ProtectedRoute.tsx` | Route protection & role checking          |

## 🔐 How Authentication Works

1. **User Signs Up**

   - Enters details on signup page
   - Frontend sends to `/api/auth/signup`
   - Backend hashes password & saves to MongoDB
   - Returns JWT token
   - Token stored in browser's localStorage

2. **User Signs In**

   - Enters email & password
   - Frontend sends to `/api/auth/signin`
   - Backend validates credentials
   - Returns JWT token if correct
   - Token stored in localStorage

3. **Protected Routes**

   - Frontend checks if token exists
   - Verifies user role (rider/driver)
   - Allows or denies access
   - Token sent with every API request in `Authorization` header

4. **Token Persistence**
   - Token automatically sent to backend with each request
   - Backend verifies token signature
   - If valid, request processed
   - If expired/invalid, user logged out

## 🌐 API Endpoints

### Authentication Endpoints

**Sign Up**

- **URL**: `POST /api/auth/signup`
- **Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "password123",
    "firstName": "John",
    "lastName": "Doe",
    "phone": "9876543210",
    "role": "rider"
  }
  ```

**Sign In**

- **URL**: `POST /api/auth/signin`
- **Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "password123"
  }
  ```

**Get Profile** (Protected)

- **URL**: `GET /api/auth/profile`
- **Headers**: `Authorization: Bearer {token}`

## 📱 Frontend Components

### AuthProvider

Wraps the app and manages authentication state globally.

### ProtectedRoute

Guards routes that require authentication or specific roles.

```tsx
<Route
  path="/book"
  element={
    <ProtectedRoute requiredRole={["rider"]}>
      <BookRidePage />
    </ProtectedRoute>
  }
/>
```

### useAuth Hook

Access auth state and functions anywhere in the app.

```tsx
const { user, isAuthenticated, signin, signup, logout } = useAuth();
```

## 🛠️ Common Tasks

### Add a New Protected Route

```tsx
<Route
  path="/my-page"
  element={
    <ProtectedRoute requiredRole={["rider"]}>
      <MyPage />
    </ProtectedRoute>
  }
/>
```

### Access User Info in a Component

```tsx
import { useAuth } from "@/context/AuthContext";

function MyComponent() {
  const { user, isAuthenticated } = useAuth();

  if (!isAuthenticated) return <div>Please login</div>;

  return <div>Hello {user?.firstName}!</div>;
}
```

### Log Out User

```tsx
const { logout } = useAuth();

<button onClick={logout}>Logout</button>;
```

## 🐛 Troubleshooting

| Issue                           | Solution                               |
| ------------------------------- | -------------------------------------- |
| "Cannot find module 'mongoose'" | Run `npm install` in backend folder    |
| "Cannot find module 'axios'"    | Run `npm install` in frontend folder   |
| CORS errors                     | Ensure backend is running on port 5000 |
| "Invalid token" error           | Check backend JWT_SECRET matches       |
| Form validation errors          | Check all fields are filled correctly  |
| MongoDB connection error        | Ensure MongoDB is running (mongod)     |
| "Port 5000 already in use"      | Change PORT in backend `.env`          |

## 📚 Next Steps

1. ✅ Authentication complete
2. ⏭️ Create ride booking endpoints
3. ⏭️ Implement real-time tracking with WebSockets
4. ⏭️ Add driver matching algorithm
5. ⏭️ Implement fare calculation
6. ⏭️ Add payment integration
7. ⏭️ Create admin dashboard

## 🎯 Features Implemented

✅ User registration with role selection  
✅ User login with JWT tokens  
✅ Password hashing with bcrypt  
✅ Protected routes with role-based access  
✅ Automatic session persistence  
✅ Error handling and validation  
✅ Modern UI with TaxiHub branding  
✅ Sign in/Sign up pages  
✅ Axios API client with token injection  
✅ Authentication context provider

---

**Happy coding! 🚀**

For more details, see `AUTHENTICATION_SETUP.md`

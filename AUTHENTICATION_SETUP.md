# Authentication Setup Guide

## Frontend Authentication Integration

Complete JWT-based authentication system with Sign In and Sign Up pages integrated into your TaxiHub application.

### 📁 Files Created

#### 1. **Authentication Context** (`src/context/AuthContext.tsx`)

- Global state management for authentication
- Handles user login, logout, and session management
- Provides `useAuth()` hook for easy access
- Automatically checks for valid tokens on app load

#### 2. **Auth API Service** (`src/lib/authAPI.ts`)

- Axios client with automatic token injection
- API methods: `signup()`, `signin()`, `getProfile()`
- Handles token storage and retrieval from localStorage
- Automatic authorization header setup

#### 3. **Protected Routes** (`src/components/ProtectedRoute.tsx`)

- Guards pages that require authentication
- Role-based access control (rider, driver, admin)
- Automatic redirect to signin for unauthenticated users
- Shows loading state while verifying authentication

#### 4. **Sign In Page** (`src/pages/SigninPage.tsx`)

- Email/password login form
- Error handling and display
- Loading states during authentication
- Link to signup page for new users
- Modern UI with TaxiHub branding

#### 5. **Sign Up Page** (`src/pages/SignupPage.tsx`)

- Role selection (Rider or Driver)
- Form validation for all fields
- Password security requirements
- Error display and handling
- Link back to signin page
- Role-specific instructions

#### 6. **Auth Hook** (`src/hooks/useAuthUser.ts`)

- Extended useAuth hook with role checking
- Properties: `isRider`, `isDriver`, `isAdmin`
- Useful for conditional rendering based on user role

### 🔧 Configuration

#### Environment Variables

Create a `.env` file in the frontend folder:

```env
VITE_API_URL=http://localhost:5000/api
```

For production, update to your backend URL:

```env
VITE_API_URL=https://your-api.com/api
```

### 🚀 Usage

#### 1. **Install Dependencies**

```bash
cd frontend
npm install
```

#### 2. **Start Development Server**

```bash
npm run dev
```

#### 3. **Access Authentication Pages**

- Sign Up: `http://localhost:5173/signup`
- Sign In: `http://localhost:5173/signin`
- Home: `http://localhost:5173/` (protected pages redirect here)

### 📝 Component Examples

#### Using Authentication Context

```tsx
import { useAuth } from "@/context/AuthContext";

function MyComponent() {
  const { user, isAuthenticated, logout } = useAuth();

  if (!isAuthenticated) return <div>Not logged in</div>;

  return (
    <div>
      <p>Welcome, {user?.firstName}!</p>
      <button onClick={logout}>Logout</button>
    </div>
  );
}
```

#### Using Auth Hook with Role Checking

```tsx
import { useAuthUser } from "@/hooks/useAuthUser";

function DriverOnly() {
  const { isDriver, user } = useAuthUser();

  if (!isDriver) return <div>Not a driver</div>;

  return <div>Driver Dashboard: {user?.firstName}</div>;
}
```

#### Protecting Routes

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

### 🔐 Security Features

✅ **JWT Token Storage** - Secure token storage in localStorage  
✅ **Automatic Token Injection** - Token automatically added to all API requests  
✅ **Role-Based Access** - Routes protected by user role  
✅ **Session Persistence** - User session restored on page refresh  
✅ **Error Handling** - Clear error messages for failed authentication  
✅ **Token Expiration** - Backend validates token expiry (7 days)

### 🔗 Backend Integration

The frontend connects to backend endpoints:

- `POST /api/auth/signup` - Create account
- `POST /api/auth/signin` - Login
- `GET /api/auth/profile` - Get logged-in user info

Backend should be running on `http://localhost:5000` by default.

### 📱 User Flow

1. **New User**

   - Clicks "Sign Up"
   - Selects role (Rider/Driver)
   - Fills registration form
   - Account created, automatically logged in

2. **Existing User**

   - Clicks "Sign In"
   - Enters email & password
   - Redirected to home page
   - Token stored in localStorage

3. **Protected Pages**
   - User tries accessing `/book` (rider only)
   - ProtectedRoute checks authentication
   - If not logged in, redirect to signin
   - If wrong role, show access denied

### 🐛 Troubleshooting

**"Invalid token" error**

- Backend JWT_SECRET doesn't match
- Token has expired (7 days)
- Check `.env` JWT_SECRET is set

**CORS errors**

- Backend not running
- Backend CORS not configured
- Check backend is on `http://localhost:5000`

**Pages not protecting**

- ProtectedRoute not wrapping route
- User role not matching requiredRole
- Token not being stored in localStorage

### 🔄 Authentication Flow Diagram

```
User Signs Up/In
        ↓
Frontend validates form
        ↓
Sends credentials to /api/auth/signup or /signin
        ↓
Backend verifies & returns JWT token
        ↓
Token stored in localStorage
        ↓
User data stored in AuthContext
        ↓
User redirected to home page
        ↓
Token automatically sent with all API requests
        ↓
Protected routes check authentication status
```

### ✨ Next Steps

- Add password reset functionality
- Implement email verification
- Add social login (Google, GitHub)
- Create user profile edit page
- Add two-factor authentication
- Implement refresh token rotation

### 📚 Related Files Modified

- `src/App.tsx` - Added routes and AuthProvider wrapper
- `frontend/package.json` - Added axios dependency
- `.env` - Backend API URL configuration

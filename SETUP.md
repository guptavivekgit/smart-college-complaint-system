# Frontend-Backend Connection Setup Guide

This guide will help you connect the React frontend with the Node.js backend and ensure proper JWT handling, role-based routing, and error handling.

## 🚀 Quick Start

### 1. Install Dependencies

**Frontend:**
```bash
cd smart-college-complaint-frontend
npm install
```

**Backend:**
```bash
cd smart-college-complaint-backend
npm install
```

### 2. Environment Configuration

**Frontend (.env):**
```env
VITE_API_URL=http://localhost:5000/api
VITE_APP_NAME=Smart College Complaint System
VITE_APP_VERSION=1.0.0
```

**Backend (.env):**
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/smart_college_complaint
JWT_SECRET=your_super_secret_jwt_key_here
JWT_EXPIRE=7d
FRONTEND_URL=http://localhost:3000
```

### 3. Start Both Services

**Backend (Terminal 1):**
```bash
cd smart-college-complaint-backend
npm run seed
npm run dev
```

**Frontend (Terminal 2):**
```bash
cd smart-college-complaint-frontend
npm run dev
```

## 🔐 Authentication Flow

### JWT Token Management
- **Storage**: Tokens are stored in `localStorage` for persistence
- **Auto-Refresh**: Tokens are validated on app startup
- **Auto-Cleanup**: Invalid tokens are automatically removed

### Role-Based Access Control
- **Student**: Can file complaints and track status
- **Staff**: Can review and manage complaints
- **Maintenance**: Can handle assigned tasks
- **Admin**: Full system access

## 🛡️ Security Features

### CORS Configuration
The backend is configured to accept requests from `http://localhost:3000` (frontend) with credentials enabled.

### API Security
- **JWT Authentication**: All protected routes require valid JWT tokens
- **Rate Limiting**: API endpoints are rate-limited to prevent abuse
- **Input Validation**: All inputs are validated using Zod schemas
- **Error Handling**: Comprehensive error handling with user-friendly messages

## 🔧 API Integration

### Frontend API Service
The `src/utils/api.ts` file provides a centralized API service with:

- **Automatic Token Injection**: JWT tokens are automatically added to requests
- **Error Interceptors**: Global error handling with toast notifications
- **Request/Response Interceptors**: Centralized request/response processing

### React Query Integration
Custom hooks in `src/hooks/` provide:
- **Data Fetching**: `useComplaints`, `useComplaintStats`, etc.
- **Mutations**: `useCreateComplaint`, `useUpdateComplaint`, etc.
- **Caching**: Automatic caching and invalidation
- **Error Handling**: Built-in error handling with retry logic

## 📱 Testing the Connection

### 1. Health Check
Visit `http://localhost:5000/health` to verify backend is running.

### 2. Login Test
Use these credentials to test authentication:
- **Admin**: admin@college.edu / admin123
- **Student**: alice.brown@college.edu / student123
- **Staff**: john.smith@college.edu / staff123
- **Maintenance**: sarah.johnson@college.edu / maintenance123

### 3. API Test
Open browser dev tools and check Network tab:
- Login should send POST to `/api/auth/login`
- Dashboard should fetch data from `/api/complaints/stats`
- Complaint creation should POST to `/api/complaints`

## 🐛 Troubleshooting

### Common Issues

#### 1. CORS Errors
**Problem**: "Access-Control-Allow-Origin" errors
**Solution**: Ensure backend is running and CORS is configured correctly in `src/app.ts`

#### 2. JWT Token Issues
**Problem**: "Session expired" errors immediately after login
**Solution**: Check JWT_SECRET in backend .env file

#### 3. Network Errors
**Problem**: "Network error" in frontend
**Solution**: Ensure both frontend and backend are running on correct ports

#### 4. Validation Errors
**Problem**: Form submissions failing validation
**Solution**: Check Zod schemas in `src/utils/validation.ts`

### Debug Steps

1. **Check Backend Health**: Visit `http://localhost:5000/health`
2. **Check Frontend Console**: Look for JavaScript errors
3. **Check Network Tab**: Verify API requests are being sent
4. **Check Storage**: Verify JWT token is in localStorage
5. **Check Headers**: Verify Authorization header is present

## 🔄 Data Flow

### Login Flow
1. User enters credentials
2. Frontend sends POST to `/api/auth/login`
3. Backend validates credentials
4. Backend returns JWT token and user data
5. Frontend stores token and user data
6. Frontend redirects to dashboard

### Complaint Creation Flow
1. User fills complaint form
2. Frontend validates form with Zod
3. Frontend sends POST to `/api/complaints` with JWT token
4. Backend validates JWT and data
5. Backend creates complaint and returns data
6. Frontend updates UI and cache

### Auto-Assignment Flow
1. High/urgent priority complaint created
2. Backend automatically assigns to maintenance staff
3. Backend returns updated complaint data
4. Frontend displays assignment information

## 📊 Monitoring

### Frontend
- **React Query DevTools**: Install browser extension for debugging
- **Console Logs**: Check for API errors and warnings
- **Network Tab**: Monitor API requests and responses

### Backend
- **Winston Logs**: Check backend console for detailed logs
- **MongoDB**: Verify data is being stored correctly
- **JWT Tokens**: Monitor token expiration and validation

## 🚀 Production Deployment

### Environment Variables
Update environment variables for production:
- `VITE_API_URL`: Point to production backend URL
- `FRONTEND_URL`: Update to production frontend URL
- `JWT_SECRET`: Use a strong, unique secret

### Build Process
```bash
# Frontend
npm run build

# Backend
npm run build
npm start
```

## 🔧 Development Tips

### Hot Reload
Both frontend and backend support hot reload during development.

### API Testing
Use browser dev tools or Postman to test API endpoints directly.

### Data Seeding
Run `npm run seed` in backend to populate sample data for testing.

### Code Quality
- ESLint and Prettier are configured for code formatting
- TypeScript provides type safety
- Zod ensures runtime validation

## 📚 Additional Resources

- [React Query Documentation](https://react-query.tanstack.com/)
- [Zod Validation](https://zod.dev/)
- [JWT Authentication](https://jwt.io/)
- [Express.js Security](https://expressjs.com/en/advanced/best-practice-security.html)

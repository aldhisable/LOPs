# API Documentation - LOPs Dashboard

Panduan lengkap untuk mengintegrasikan API dengan LOPs Dashboard.

## 🌐 API Configuration

### Base URL

Konfigurasi base URL di `.env.local`:

```env
REACT_APP_API_URL=http://localhost:3001
```

### API Timeout

```env
REACT_APP_API_TIMEOUT=30000  # 30 seconds
```

## 🔌 API Service Setup

### Service File Structure

```
src/services/
├── api.js              # Axios configuration
├── auth.service.js     # Authentication endpoints
├── dashboard.service.js # Dashboard endpoints
└── user.service.js     # User endpoints
```

### Axios Configuration

```javascript
// src/services/api.js
import axios from 'axios';

const api = axios.create({
  baseURL: process.env.REACT_APP_API_URL,
  timeout: process.env.REACT_APP_API_TIMEOUT,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Request Interceptor
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('authToken');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response Interceptor
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // Handle unauthorized
      localStorage.removeItem('authToken');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default api;
```

## 🔐 Authentication API

### Login

```javascript
// src/services/auth.service.js
import api from './api';

export const authService = {
  login: (email, password) =>
    api.post('/auth/login', { email, password }),

  logout: () =>
    api.post('/auth/logout'),

  refresh: () =>
    api.post('/auth/refresh'),

  getCurrentUser: () =>
    api.get('/auth/me'),
};
```

### Using Authentication Service

```jsx
// src/pages/Login.jsx
import { useState } from 'react';
import { authService } from '../services/auth.service';

const Login = () => {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [error, setError] = useState('');

  const handleLogin = async (e) => {
    e.preventDefault();
    try {
      const response = await authService.login(email, password);
      localStorage.setItem('authToken', response.data.token);
      // Redirect ke dashboard
      window.location.href = '/dashboard';
    } catch (err) {
      setError(err.response?.data?.message || 'Login failed');
    }
  };

  return (
    <form onSubmit={handleLogin}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="Email"
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="Password"
      />
      {error && <p className="error">{error}</p>}
      <button type="submit">Login</button>
    </form>
  );
};

export default Login;
```

## 📊 Dashboard API

```javascript
// src/services/dashboard.service.js
import api from './api';

export const dashboardService = {
  // Get dashboard stats
  getStats: () =>
    api.get('/dashboard/stats'),

  // Get dashboard data for specific period
  getData: (startDate, endDate) =>
    api.get('/dashboard/data', {
      params: { startDate, endDate },
    }),

  // Get charts data
  getCharts: () =>
    api.get('/dashboard/charts'),

  // Get analytics
  getAnalytics: (metric) =>
    api.get(`/dashboard/analytics/${metric}`),
};
```

### Using Dashboard Service in Component

```jsx
// src/pages/Dashboard.jsx
import { useState, useEffect } from 'react';
import { dashboardService } from '../services/dashboard.service';
import Loading from '../components/common/Loading';

const Dashboard = () => {
  const [stats, setStats] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');

  useEffect(() => {
    const fetchStats = async () => {
      try {
        const response = await dashboardService.getStats();
        setStats(response.data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchStats();
  }, []);

  if (loading) return <Loading />;
  if (error) return <div className="error">{error}</div>;

  return (
    <div className="dashboard">
      {/* Render stats */}
      <h1>Dashboard Stats</h1>
      <pre>{JSON.stringify(stats, null, 2)}</pre>
    </div>
  );
};

export default Dashboard;
```

## 👥 User API

```javascript
// src/services/user.service.js
import api from './api';

export const userService = {
  // Get all users
  getUsers: (page = 1, limit = 10) =>
    api.get('/users', { params: { page, limit } }),

  // Get user by ID
  getUserById: (id) =>
    api.get(`/users/${id}`),

  // Create new user
  createUser: (userData) =>
    api.post('/users', userData),

  // Update user
  updateUser: (id, userData) =>
    api.put(`/users/${id}`, userData),

  // Delete user
  deleteUser: (id) =>
    api.delete(`/users/${id}`),

  // Update profile
  updateProfile: (userData) =>
    api.put('/users/profile', userData),
};
```

## 🔍 Error Handling

```javascript
// src/utils/errorHandler.js
export const handleApiError = (error) => {
  const statusCode = error.response?.status;
  const message = error.response?.data?.message;

  switch (statusCode) {
    case 400:
      return 'Bad request. Please check your input.';
    case 401:
      return 'Unauthorized. Please login again.';
    case 403:
      return 'Forbidden. You do not have permission.';
    case 404:
      return 'Resource not found.';
    case 500:
      return 'Server error. Please try again later.';
    default:
      return message || 'An error occurred. Please try again.';
  }
};
```

### Using Error Handler

```jsx
try {
  const response = await dashboardService.getStats();
  setStats(response.data);
} catch (error) {
  const errorMessage = handleApiError(error);
  setError(errorMessage);
}
```

## 🧪 API Testing

### Using Postman

1. Create new request
2. Set method (GET, POST, etc.)
3. Set URL: `http://localhost:3001/api/endpoint`
4. Add headers:
   ```
   Content-Type: application/json
   Authorization: Bearer YOUR_TOKEN
   ```
5. Add body (untuk POST/PUT)
6. Send request

### Using cURL

```bash
# GET request
curl -X GET http://localhost:3001/api/stats \
  -H "Authorization: Bearer YOUR_TOKEN"

# POST request
curl -X POST http://localhost:3001/api/users \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"name": "John", "email": "john@example.com"}'
```

## 📝 Request Examples

### GET Request
```javascript
const response = await api.get('/dashboard/stats');
```

### POST Request
```javascript
const response = await api.post('/users', {
  name: 'John Doe',
  email: 'john@example.com',
});
```

### PUT Request
```javascript
const response = await api.put('/users/1', {
  name: 'Jane Doe',
  email: 'jane@example.com',
});
```

### DELETE Request
```javascript
const response = await api.delete('/users/1');
```

## 🔄 Handling Async Operations

### Using async/await

```javascript
const fetchData = async () => {
  try {
    const response = await api.get('/data');
    console.log(response.data);
  } catch (error) {
    console.error(error);
  }
};
```

### Using Promises

```javascript
api.get('/data')
  .then((response) => {
    console.log(response.data);
  })
  .catch((error) => {
    console.error(error);
  });
```

## 🔒 Security Best Practices

1. **Never expose sensitive data in client-side code**
2. **Use environment variables for API URLs**
3. **Always validate input before sending to API**
4. **Implement HTTPS in production**
5. **Use secure token storage** (localStorage/sessionStorage)
6. **Implement CORS properly**
7. **Add rate limiting**
8. **Sanitize all outputs**

---

**For more information about API integration, check the Setup Guide and Component Guide.**

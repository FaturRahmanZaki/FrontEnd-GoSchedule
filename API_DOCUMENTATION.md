# GoSchedule API Documentation

## Base URL

```
http://localhost:8080
```

## Authentication

This API uses **JWT (JSON Web Token)** for authentication. After login, include the token in the Authorization header:

```
Authorization: Bearer <your_jwt_token>
```

## Data Models

### User

```typescript
{
  id: number;
  username: string;
  email: string;
  role: "user" | "admin";
  created_at: string; // ISO 8601 format
  updated_at: string; // ISO 8601 format
}
```

### Event

```typescript
{
  id: number;
  name: string;
  total_tickets: number;
  available_tickets: number;
  created_at: string; // ISO 8601 format
  updated_at: string; // ISO 8601 format
}
```

### Booking

```typescript
{
  id: number;
  user_id: number;
  event_id: number;
  quantity: number;
  status: string;
  created_at: string; // ISO 8601 format
}
```

### Locked Account

```typescript
{
  username: string;
  locked_at: string; // ISO 8601 format
  failed_attempts: number;
}
```

## Rate Limiting

The API implements rate limiting on various endpoints:

| Endpoint    | Limit          | Window                    |
| ----------- | -------------- | ------------------------- |
| `/login`    | 5 requests     | 1 minute                  |
| `/register` | 3 requests     | 1 hour                    |
| `/logout`   | 10 requests    | 1 minute                  |
| `/book`     | 5 burst tokens | Refills at 1 token/second |

**Rate Limit Response (429)**

```json
{
  "error": "Rate limit exceeded. Please try again later."
}
```

## Account Lockout

After **5 failed login attempts**, the account will be automatically locked. Only admins can unlock accounts.

**Locked Account Response (403)**

```json
{
  "error": "Account is locked due to multiple failed login attempts"
}
```

---

## Public Endpoints

### 1. Register User

**Endpoint:** `POST /register`

**Request Body:**

```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "securePassword123"
}
```

**Success Response (201 Created):**

```json
{
  "message": "User registered successfully",
  "user_id": 1
}
```

**Error Responses:**

- **400 Bad Request** - Invalid input

```json
{
  "error": "Username already exists"
}
```

- **429 Too Many Requests** - Rate limit exceeded (3 per hour)

---

### 2. Login

**Endpoint:** `POST /login`

**Request Body:**

```json
{
  "username": "john_doe",
  "password": "securePassword123"
}
```

**Success Response (200 OK):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com",
    "role": "user",
    "created_at": "2024-12-03T08:00:00Z",
    "updated_at": "2024-12-03T08:00:00Z"
  }
}
```

**Error Responses:**

- **401 Unauthorized** - Invalid credentials

```json
{
  "error": "Invalid username or password"
}
```

- **403 Forbidden** - Account locked

```json
{
  "error": "Account is locked due to multiple failed login attempts"
}
```

- **429 Too Many Requests** - Rate limit exceeded (5 per minute)

---

## Protected Endpoints (User)

> **Requires:** Valid JWT token in Authorization header

### 3. Book Ticket

**Endpoint:** `POST /book`

**Headers:**

```
Authorization: Bearer <your_token>
Content-Type: application/json
```

**Request Body:**

```json
{
  "event_id": 123,
  "quantity": 2
}
```

**Success Response (200 OK):**

```json
{
  "message": "Booking successful",
  "booking_id": 456,
  "total_amount": 100.0
}
```

**Error Responses:**

- **400 Bad Request** - Invalid input

```json
{
  "error": "Invalid event_id or quantity"
}
```

- **401 Unauthorized** - Missing or invalid token

```json
{
  "error": "Unauthorized"
}
```

- **404 Not Found** - Event not found

```json
{
  "error": "Event not found"
}
```

- **429 Too Many Requests** - Rate limit exceeded (Token bucket: 5 burst, 1/sec refill)

---

### 4. Logout

**Endpoint:** `POST /logout`

**Headers:**

```
Authorization: Bearer <your_token>
```

**Success Response (200 OK):**

```json
{
  "message": "Logged out successfully"
}
```

**Error Responses:**

- **401 Unauthorized** - Missing or invalid token

```json
{
  "error": "Unauthorized"
}
```

- **429 Too Many Requests** - Rate limit exceeded (10 per minute)

---

## Admin Endpoints

> **Requires:** Valid JWT token + Admin role

### 5. Create Event

**Endpoint:** `POST /admin/events`

**Headers:**

```
Authorization: Bearer <admin_token>
Content-Type: application/json
```

**Request Body:**

```json
{
  "name": "Concert 2024",
  "description": "Amazing concert event",
  "date": "2024-12-31T20:00:00Z",
  "price": 150.0,
  "total_tickets": 1000
}
```

**Success Response (201 Created):**

```json
{
  "message": "Event created successfully",
  "event_id": 1
}
```

**Error Responses:**

- **400 Bad Request** - Invalid input

```json
{
  "error": "Invalid event data"
}
```

- **401 Unauthorized** - Missing or invalid token

```json
{
  "error": "Unauthorized"
}
```

- **403 Forbidden** - Not admin

```json
{
  "error": "Admin access required"
}
```

---

### 6. Unlock Account

**Endpoint:** `POST /admin/unlock-account`

**Headers:**

```
Authorization: Bearer <admin_token>
Content-Type: application/json
```

**Request Body:**

```json
{
  "username": "locked_user"
}
```

**Success Response (200 OK):**

```json
{
  "message": "Account unlocked successfully"
}
```

**Error Responses:**

- **400 Bad Request** - Invalid username

```json
{
  "error": "Username is required"
}
```

- **401 Unauthorized** - Missing or invalid token

```json
{
  "error": "Unauthorized"
}
```

- **403 Forbidden** - Not admin

```json
{
  "error": "Admin access required"
}
```

- **404 Not Found** - User not found or not locked

```json
{
  "error": "User not found or account is not locked"
}
```

---

### 7. Get Locked Accounts

**Endpoint:** `GET /admin/locked-accounts`

**Headers:**

```
Authorization: Bearer <admin_token>
```

**Success Response (200 OK):**

```json
{
  "locked_accounts": [
    {
      "username": "user1",
      "locked_at": "2024-12-03T08:00:00Z",
      "failed_attempts": 5
    },
    {
      "username": "user2",
      "locked_at": "2024-12-03T07:30:00Z",
      "failed_attempts": 5
    }
  ]
}
```

**Error Responses:**

- **401 Unauthorized** - Missing or invalid token

```json
{
  "error": "Unauthorized"
}
```

- **403 Forbidden** - Not admin

```json
{
  "error": "Admin access required"
}
```

---

## Authentication Flow

### For Regular Users:

1. **Register** → `POST /register`
2. **Login** → `POST /login` → Receive JWT token
3. **Use Protected Endpoints** → Include token in `Authorization: Bearer <token>`
4. **Book Tickets** → `POST /book`
5. **Logout** → `POST /logout` → Token is blacklisted

### For Admin Users:

1. **Login** → `POST /login` → Receive JWT token (with admin role)
2. **Create Events** → `POST /admin/events`
3. **Manage Locked Accounts** → `GET /admin/locked-accounts`, `POST /admin/unlock-account`
4. **Logout** → `POST /logout`

---

## Error Handling

All error responses follow this format:

```json
{
  "error": "Error message description"
}
```

### Common HTTP Status Codes:

| Code | Meaning               | Description                                |
| ---- | --------------------- | ------------------------------------------ |
| 200  | OK                    | Request successful                         |
| 201  | Created               | Resource created successfully              |
| 400  | Bad Request           | Invalid input data                         |
| 401  | Unauthorized          | Missing or invalid authentication          |
| 403  | Forbidden             | Insufficient permissions or account locked |
| 404  | Not Found             | Resource not found                         |
| 429  | Too Many Requests     | Rate limit exceeded                        |
| 500  | Internal Server Error | Server error                               |

---

## Frontend Implementation Tips

### 1. Token Management

- Store JWT token securely (localStorage or httpOnly cookie)
- Include token in all protected requests
- Handle 401 responses by redirecting to login
- Clear token on logout

### 2. Rate Limiting Handling

- Show user-friendly messages on 429 errors
- Implement exponential backoff for retries
- Display countdown timer for rate limit reset

### 3. Account Lockout Handling

- Show clear message when account is locked
- Provide contact information for admin
- Implement "Forgot Password" flow (if available)

### 4. Role-Based UI

- Hide admin features for regular users
- Check user role from login response
- Implement route guards for admin pages

### 5. Error Handling

- Display user-friendly error messages
- Log errors for debugging
- Implement global error handler
- Show loading states during API calls

---

## Example Frontend Code (React/TypeScript)

### API Service

```typescript
const API_BASE_URL = "http://localhost:8080";

const getAuthHeader = () => {
  const token = localStorage.getItem("jwt_token");
  return token ? { Authorization: `Bearer ${token}` } : {};
};

export const api = {
  register: async (data: {
    username: string;
    email: string;
    password: string;
  }) => {
    const response = await fetch(`${API_BASE_URL}/register`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(data),
    });
    return response.json();
  },

  login: async (data: { username: string; password: string }) => {
    const response = await fetch(`${API_BASE_URL}/login`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(data),
    });
    const result = await response.json();
    if (response.ok && result.token) {
      localStorage.setItem("jwt_token", result.token);
    }
    return result;
  },

  bookTicket: async (data: { event_id: number; quantity: number }) => {
    const response = await fetch(`${API_BASE_URL}/book`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        ...getAuthHeader(),
      },
      body: JSON.stringify(data),
    });
    return response.json();
  },

  logout: async () => {
    const response = await fetch(`${API_BASE_URL}/logout`, {
      method: "POST",
      headers: getAuthHeader(),
    });
    localStorage.removeItem("jwt_token");
    return response.json();
  },

  // Admin endpoints
  createEvent: async (data: any) => {
    const response = await fetch(`${API_BASE_URL}/admin/events`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        ...getAuthHeader(),
      },
      body: JSON.stringify(data),
    });
    return response.json();
  },

  getLockedAccounts: async () => {
    const response = await fetch(`${API_BASE_URL}/admin/locked-accounts`, {
      headers: getAuthHeader(),
    });
    return response.json();
  },

  unlockAccount: async (username: string) => {
    const response = await fetch(`${API_BASE_URL}/admin/unlock-account`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        ...getAuthHeader(),
      },
      body: JSON.stringify({ username }),
    });
    return response.json();
  },
};
```

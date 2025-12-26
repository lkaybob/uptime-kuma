# Headless API Access Guide for Uptime Kuma

This document explains how to access Uptime Kuma programmatically without using the web UI, both via REST API and WebSocket API.

## Table of Contents

1. [REST API Access](#rest-api-access)
2. [WebSocket API Access](#websocket-api-access)
3. [Authentication Methods](#authentication-methods)
4. [Examples](#examples)

---

## REST API Access

### Public Endpoints (No Authentication Required)

```bash
# Push monitor status update
curl "https://your-instance/api/push/YOUR_PUSH_TOKEN?status=up&msg=OK&ping=50"

# Get status page data
curl "https://your-instance/api/status-page/your-slug"

# Get heartbeat data
curl "https://your-instance/api/status-page/your-slug/heartbeat"

# Get status badges
curl "https://your-instance/api/badge/MONITOR_ID/status"
curl "https://your-instance/api/badge/MONITOR_ID/uptime/24"
curl "https://your-instance/api/badge/MONITOR_ID/ping/24"
curl "https://your-instance/api/badge/MONITOR_ID/cert-exp"
```

### Protected Endpoints (Requires Authentication)

```bash
# Prometheus metrics endpoint
curl -u "username:password" "https://your-instance/metrics"

# With API key (format: uk<ID>_<KEY>)
curl -u "username:uk1_your_api_key_here" "https://your-instance/metrics"
```

**Implementation Reference:**
- Auth middleware: `server/auth.js:158-179` (`apiAuth` function)
- Metrics endpoint: `server/server.js:303`

---

## WebSocket API Access

### Server Implementation

The WebSocket API is powered by **Socket.IO** and exposed through the same HTTP server as the web UI.

**Key Implementation Files:**

1. **Socket.IO Server Initialization**
   File: `server/uptime-kuma-server.js:136-187`
   ```javascript
   this.io = new Server(this.httpServer, {
       cors,
       allowRequest: async (req, callback) => {
           // Connection validation and origin checking
       }
   });
   ```

2. **Connection Handler**
   File: `server/server.js:334`
   ```javascript
   io.on("connection", async (socket) => {
       // Socket event handlers registered here
   });
   ```

3. **WebSocket Origin Check**
   File: `server/uptime-kuma-server.js:154-184`

   By default, WebSocket connections validate the `Origin` header for security. You can bypass this check:
   ```bash
   # Environment variable to bypass origin check
   export UPTIME_KUMA_WS_ORIGIN_CHECK=bypass
   ```

### Connection URL

Connect to the Socket.IO server at:
```
ws://your-instance:3001/socket.io/
wss://your-instance/socket.io/  # for HTTPS
```

### Available Socket Events

#### Authentication Events

- **`login`** - Login with username/password
  Implementation: `server/server.js:400-481`
  ```javascript
  socket.emit("login", {
      username: "admin",
      password: "password123",
      token: "optional_2fa_token"  // if 2FA is enabled
  }, (response) => {
      if (response.ok) {
          console.log("JWT Token:", response.token);
      }
  });
  ```

- **`loginByToken`** - Login with JWT token
  Implementation: `server/server.js:347-397`
  ```javascript
  socket.emit("loginByToken", jwtToken, (response) => {
      if (response.ok) {
          console.log("Authenticated successfully");
      }
  });
  ```

- **`logout`** - Logout current session
  Implementation: `server/server.js:484-496`

#### Monitor Management Events

- **`add`** - Create a new monitor
  Implementation: `server/server.js:709-775`

- **`editMonitor`** - Update an existing monitor
  Implementation: `server/server.js:778-940`

- **`getMonitorList`** - Get all monitors
  Implementation: `server/server.js:942-956`

- **`getMonitor`** - Get a specific monitor by ID
  Implementation: `server/server.js:958-983`

- **`getMonitorBeats`** - Get heartbeat data for a monitor
  Implementation: `server/server.js:1001-1034`

- **`resumeMonitor`** - Start/resume a monitor
  Implementation: `server/server.js:1037-1055`

- **`pauseMonitor`** - Pause a monitor
  Implementation: `server/server.js:1057-1075`

- **`deleteMonitor`** - Delete a monitor
  Implementation: `server/server.js:1077-1163`

#### Tag Management Events

- **`getTags`** - Get all tags (Implementation: `server/server.js:1165-1182`)
- **`addTag`** - Create a new tag (Implementation: `server/server.js:1184-1204`)
- **`editTag`** - Update a tag (Implementation: `server/server.js:1206-1236`)
- **`deleteTag`** - Delete a tag (Implementation: `server/server.js:1238-1256`)
- **`addMonitorTag`** - Add tag to monitor (Implementation: `server/server.js:1258-1282`)
- **`editMonitorTag`** - Update monitor tag (Implementation: `server/server.js:1284-1308`)
- **`deleteMonitorTag`** - Remove tag from monitor (Implementation: `server/server.js:1310-1334`)

#### Heartbeat & Statistics Events

- **`monitorImportantHeartbeatListCount`** - Get count of important events (Implementation: `server/server.js:1336-1359`)
- **`monitorImportantHeartbeatListPaged`** - Get paginated important events (Implementation: `server/server.js:1361-1400`)
- **`clearEvents`** - Clear event messages (Implementation: `server/server.js:1619-1641`)
- **`clearHeartbeats`** - Clear heartbeat data (Implementation: `server/server.js:1643-1667`)
- **`clearStatistics`** - Clear all statistics (Implementation: `server/server.js:1669-1692`)

#### Settings & Configuration Events

- **`getSettings`** - Get application settings (Implementation: `server/server.js:1434-1454`)
- **`setSettings`** - Update application settings (Implementation: `server/server.js:1456-1517`)
- **`changePassword`** - Change user password (Implementation: `server/server.js:1402-1432`)

#### Notification Events

- **`addNotification`** - Add/edit notification (Implementation: `server/server.js:1520-1540`)
- **`deleteNotification`** - Delete notification (Implementation: `server/server.js:1542-1561`)
- **`testNotification`** - Test notification (Implementation: `server/server.js:1563-1582`)

#### 2FA Events

- **`prepare2FA`** - Prepare 2FA setup (Implementation: `server/server.js:498-544`)
- **`save2FA`** - Enable 2FA (Implementation: `server/server.js:546-577`)
- **`disable2FA`** - Disable 2FA (Implementation: `server/server.js:579-607`)
- **`verifyToken`** - Verify 2FA token (Implementation: `server/server.js:609-640`)
- **`twoFAStatus`** - Get 2FA status (Implementation: `server/server.js:642-667`)

#### Setup Events

- **`needSetup`** - Check if initial setup is required (Implementation: `server/server.js:669-671`)
- **`setup`** - Initial setup with first user (Implementation: `server/server.js:673-702`)

### Additional Socket Handlers

The server also includes specialized socket handlers loaded from separate modules:

- **Status Page Handler** - `server/socket-handlers/status-page-socket-handler.js`
- **Cloudflared Handler** - `server/socket-handlers/cloudflared-socket-handler.js`
- **Database Handler** - `server/socket-handlers/database-socket-handler.js`
- **Proxy Handler** - `server/socket-handlers/proxy-socket-handler.js`
- **Docker Handler** - `server/socket-handlers/docker-socket-handler.js`
- **Maintenance Handler** - `server/socket-handlers/maintenance-socket-handler.js`
- **API Key Handler** - `server/socket-handlers/api-key-socket-handler.js`
- **Remote Browser Handler** - `server/socket-handlers/remote-browser-socket-handler.js`
- **General Handler** - `server/socket-handlers/general-socket-handler.js`
- **Chart Handler** - `server/socket-handlers/chart-socket-handler.js`

All handlers are registered at: `server/server.js:1695-1704`

---

## Authentication Methods

### 1. HTTP Basic Authentication (REST API)

**User-based Authentication**
Implementation: `server/auth.js:109-126`
```bash
curl -u "username:password" https://your-instance/metrics
```

**API Key-based Authentication**
Implementation: `server/auth.js:82-100`
```bash
# Format: uk<ID>_<KEY>
curl -u "username:uk1_your_api_key_value" https://your-instance/metrics
```

**Rate Limits:**
- Login attempts: 20 requests/minute (`server/rate-limiter.js`)
- API calls with API keys: 60 requests/minute (`server/rate-limiter.js`)

### 2. WebSocket Authentication

**Via Socket.IO Events:**

1. Username/Password Login (Implementation: `server/server.js:400-481`)
2. JWT Token Login (Implementation: `server/server.js:347-397`)

**Note:** HTTP Basic Auth is NOT used for WebSocket connections. Authentication happens through Socket.IO events after connection is established.

### 3. API Key Management

API keys can be created and managed via WebSocket API:
- **Handler:** `server/socket-handlers/api-key-socket-handler.js`
- **Format:** `uk<ID>_<clearKey>` (generated when creating keys)
- **Features:**
  - Expiration dates
  - Enable/disable individually
  - Separate rate limiting (60 req/min)
  - Stored as hashed values in database

**Verification Implementation:** `server/auth.js:44-66`

---

## Examples

### Example 1: Node.js Socket.IO Client

```javascript
const io = require("socket.io-client");

// Connect to Uptime Kuma WebSocket server
const socket = io("https://your-instance", {
    transports: ["websocket"],
    rejectUnauthorized: true  // set to false for self-signed certs
});

socket.on("connect", () => {
    console.log("Connected to Uptime Kuma WebSocket");

    // Login
    socket.emit("login", {
        username: "admin",
        password: "your_password"
    }, (response) => {
        if (response.ok) {
            console.log("Logged in successfully");
            console.log("JWT Token:", response.token);

            // Get monitor list
            socket.emit("getMonitorList", (response) => {
                if (response.ok) {
                    console.log("Monitors retrieved successfully");
                }
            });
        } else {
            console.error("Login failed:", response.msg);
        }
    });
});

socket.on("monitorList", (data) => {
    console.log("Monitor List:", data);
});

socket.on("disconnect", () => {
    console.log("Disconnected from Uptime Kuma");
});
```

### Example 2: Python Socket.IO Client

```python
import socketio

sio = socketio.Client()

@sio.event
def connect():
    print("Connected to Uptime Kuma WebSocket")

    # Login
    sio.emit("login", {
        "username": "admin",
        "password": "your_password"
    }, callback=on_login_response)

def on_login_response(response):
    if response.get("ok"):
        print("Logged in successfully")
        print(f"JWT Token: {response.get('token')}")

        # Get monitor list
        sio.emit("getMonitorList", callback=on_monitor_list)
    else:
        print(f"Login failed: {response.get('msg')}")

def on_monitor_list(response):
    if response.get("ok"):
        print("Monitors retrieved successfully")

@sio.on("monitorList")
def on_monitor_list_event(data):
    print(f"Monitor List: {data}")

@sio.event
def disconnect():
    print("Disconnected from Uptime Kuma")

# Connect
sio.connect("https://your-instance", transports=["websocket"])
sio.wait()
```

### Example 3: Creating a Monitor via WebSocket

```javascript
socket.emit("add", {
    type: "http",
    name: "My Website",
    url: "https://example.com",
    interval: 60,
    maxretries: 3,
    notificationIDList: [],
    accepted_statuscodes: ["200-299"],
    active: true
}, (response) => {
    if (response.ok) {
        console.log("Monitor created with ID:", response.monitorID);
    } else {
        console.error("Failed to create monitor:", response.msg);
    }
});
```

### Example 4: Using JWT Token for Subsequent Connections

```javascript
// Save the JWT token from login response
const jwtToken = response.token;

// On next connection, use token instead of username/password
socket.emit("loginByToken", jwtToken, (response) => {
    if (response.ok) {
        console.log("Authenticated with JWT token");
    } else {
        console.error("Token authentication failed:", response.msg);
    }
});
```

### Example 5: Bypassing Origin Check for External Clients

If you're connecting from external applications and encounter origin check errors:

```bash
# Set environment variable before starting Uptime Kuma
export UPTIME_KUMA_WS_ORIGIN_CHECK=bypass
node server/server.js
```

Or in Docker:
```bash
docker run -e UPTIME_KUMA_WS_ORIGIN_CHECK=bypass louislam/uptime-kuma:1
```

**Security Note:** Only use `UPTIME_KUMA_WS_ORIGIN_CHECK=bypass` if you understand the security implications. This disables origin validation for WebSocket connections.

**Implementation Reference:** `server/uptime-kuma-server.js:154-184`

---

## Additional Notes

### CORS Configuration

- **Development Mode:** CORS is enabled for all origins (`server/uptime-kuma-server.js:129-134`)
- **Production Mode:** CORS is disabled by default for security

### WebSocket Transports

Socket.IO supports multiple transports:
- **Polling** (default, always allowed)
- **WebSocket** (subject to origin check unless bypassed)

Implementation: `server/uptime-kuma-server.js:138-186`

### Connection Logging

All WebSocket connections are logged with client IP:
```
New {transport} connection, IP = {clientIP}
```

Implementation: `server/uptime-kuma-server.js:148-149`

---

## References

- **Main Server File:** `server/server.js`
- **Uptime Kuma Server Class:** `server/uptime-kuma-server.js`
- **Authentication Module:** `server/auth.js`
- **Socket Handler Modules:** `server/socket-handlers/`
- **Push Examples:** `extra/push-examples/` (Bash, JavaScript, Python, PHP, Java, C#, PowerShell, Go)

---

## Summary

**Can Uptime Kuma be accessed headlessly without the web UI?**

✅ **Yes!** Uptime Kuma provides comprehensive headless access through:

1. **REST API** - For status queries, badges, push monitoring, and Prometheus metrics
2. **WebSocket API (Socket.IO)** - For complete monitor management, real-time updates, and all administrative functions
3. **HTTP Basic Authentication** - Supports both username/password and API keys
4. **Push Monitoring** - Allows external systems to push status updates

The WebSocket API is the primary interface for programmatic management and provides the same functionality as the web UI.

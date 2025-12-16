# Technical Documentation

## Overview

This document describes the integration of **GridStack** for dynamic dashboard layouts and the secure integration of the **Polar Sensor API** using **OAuth 2.0 Authorization Code Flow**.

The system supports animated layout transitions, persistent dashboards, and secure physiological data access.

---

## GridStack Integration

### Purpose

GridStack is used to provide a dynamic, drag-and-drop dashboard experience with support for resizing, layout persistence, and responsive behavior.

Key features include:

- User-customizable dashboards
- Runtime widget management
- Persistent layouts across sessions
- Animated transitions during layout changes

<img height="200" alt="AffectViz1" src="https://github.com/user-attachments/assets/f42c29b2-525a-47d0-934c-cc57ee53dbcd" />

---

### Architecture Flow

```mermaid
flowchart LR
    UI[UI Components]
    GS[GridStack Engine]
    SM[State Manager]
    DB[(Persistence Layer)]

    UI --> GS
    GS --> SM
    SM --> DB
```

---

## Installation

```bash
npm install gridstack
```

```ts
import 'gridstack/dist/gridstack.min.css';
```

---

## Grid Installation

```ts
import { GridStack } from 'gridstack';

const grid = GridStack.init({
  column: 12,
  cellHeight: 80,
  margin: 8,
  animate: true,
  float: false
});
```

---

## Dynamic Widget Creation

```ts
grid.addWidget({
  x: 0,
  y: 0,
  w: 4,
  h: 2,
  content: `
    <div class="widget">
      <h3>Heart Rate</h3>
      <div id="hr-chart"></div>
    </div>
  `
});
```

---

## Layout Persistence

### Save Layout

```ts
const layout = grid.save();
localStorage.setItem('dashboardLayout', JSON.stringify(layout));
```

### Restore Layout

``` Restore Layout
const savedLayout = JSON.parse(
  localStorage.getItem('dashboardLayout') || '[]'
);

grid.load(savedLayout);
```

---

### Recommended Practices

- Debounce save operations to avoid excessive writes.
- Keep widgets lightweight and lazy-load heavy visualizations.
- Persist layouts on the backend for multi-device consistency.

---

## Polar Sensor API Integration

### Overview

The Polar Sensor API provides access to physiological sensor data such as heart rate and motion data. Authentication is performed using OAuth 2.0.

---

## OAuth 2.0 Authorization Flow

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant ClientApp
    participant PolarAuth
    participant PolarAPI

    User->>ClientApp: Request access
    ClientApp->>PolarAuth: Authorization request
    PolarAuth-->>User: Login and consent
    PolarAuth-->>ClientApp: Authorization code
    ClientApp->>PolarAuth: Token exchange
    PolarAuth-->>ClientApp: Access token
    ClientApp->>PolarAPI: Authenticated request
```

---

### Application Registration

Register the application in the Polar Developer Portal and obtain the following credentials:

- CLient ID
- Client Secret
- Cleint URI

---

### Authorization Request

```http
GET https://flow.polar.com/oauth2/authorization
```

### Query Parameters

| Parameter     | Description                 |
|--------------|-----------------------------|
| response_type| code                        |
| client_id    | Application client ID       |
| redirect_uri | Registered redirect URI     |
| scope        | accesslink.read_all         |
| state        | CSRF protection token       |

example request:

```text
https://flow.polar.com/oauth2/authorization?
response_type=code&
client_id=YOUR_CLIENT_ID&
redirect_uri=https://example.com/callback&
scope=accesslink.read_all&
state=randomStateValue
```

---

### Token Exchange

```http
POST https://polarremote.com/v2/oauth2/token
```

Headers:

```http
Content-Type: application/x-www-form-urlencoded
Authorization: Basic base64(client_id:client_secret)
```

Body:

```http
grant_type=authorization_code
code=AUTHORIZATION_CODE
redirect_uri=https://example.com/callback
```

Response:

```json
{
  "access_token": "ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "x_user_id": "123456"
}
```

---

## Accessing Sensor Data

### Heart Rate Endpoint

```http
GET https://www.polaraccesslink.com/v3/users/{user-id}/heart-rate
```

```http
Authorization: Bearer ACCESS_TOKEN
```

---

### Sample Response

```json
{
  "samples": [
    {
      "timestamp": "2024-01-01T12:00:00Z",
      "hr": 72
    },
    {
      "timestamp": "2024-01-01T12:00:01Z",
      "hr": 73
    }
  ]
}
```

---

### Security Guidelines

- Never expose the client secret in frontend code
- Validate the OAuth state parameter
- Encrypt tokens at rest
- Refresh access tokens before expiration

---

### Testing and Validation

- Use Polar test users during development
- Log OAuth redirect and token errors
- Simulate sensor disconnections
- Validate token expiration handling

---

### References

- GridStack Documentation
- Polar Sensor API Documentation
- OAuth 2.0 Specification (RFC 6749)

---
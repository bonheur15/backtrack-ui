
# Backtrack Analytics API Documentation

Welcome to the Backtrack Analytics API documentation. This document provides a comprehensive overview of all available API endpoints, including their functionalities, expected data structures, and return types.

## Table of Contents

1.  [Authentication & User Management](#1-authentication--user-management)
2.  [App & Project Management](#2-app--project-management)
3.  [Analytics Data Ingestion](#3-analytics-data-ingestion)
4.  [Analytics Dashboard & Data Retrieval](#4-analytics-dashboard--data-retrieval)
5.  [Alerting & Webhook Management](#5-alerting--webhook-management)
6.  [Team Collaboration](#6-team-collaboration)
7.  [SDK Configuration](#7-sdk-configuration)

---

## 1. Authentication & User Management

**Base Path**: `/api/auth`

### `POST /api/auth/register`

Creates a new user account.

**Request Body**:

```json
{
  "email": "user@example.com",
  "password": "yourpassword"
}
```

**Returns**:

- `201 Created`: User successfully registered.
- `400 Bad Request`: Invalid email or password format.
- `409 Conflict`: An account with this email already exists.

### `POST /api/auth/login`

Authenticates a user and returns a JWT session token.

**Request Body**:

```json
{
  "email": "user@example.com",
  "password": "yourpassword"
}
```

**Returns**:

- `200 OK`: Successful login.
  ```json
  {
    "token": "your-jwt-token"
  }
  ```
- `401 Unauthorized`: Invalid credentials.

### `GET /api/auth/me`

Fetches the profile of the currently authenticated user.

**Authentication**: JWT Bearer Token required.

**Returns**:

- `200 OK`:
  ```json
  {
    "id": "user-id",
    "email": "user@example.com"
  }
  ```
- `401 Unauthorized`: Invalid or missing token.

### `POST /api/auth/logout`

Logs out the user by invalidating the session token.

**Authentication**: JWT Bearer Token required.

**Returns**:

- `200 OK`: Successfully logged out.
- `401 Unauthorized`: Invalid or missing token.

---

## 2. App & Project Management

**Base Path**: `/api/apps`

### `GET /api/apps`

Lists all applications owned by or shared with the user.

**Authentication**: JWT Bearer Token required.

**Returns**:

- `200 OK`:
  ```json
  [
    {
      "appId": "your-app-id",
      "name": "My Awesome App",
      "createdAt": "2025-07-06T12:00:00.000Z"
    }
  ]
  ```

### `POST /api/apps`

Creates a new application.

**Authentication**: JWT Bearer Token required.

**Request Body**:

```json
{
  "name": "My New App"
}
```

**Returns**:

- `201 Created`:
  ```json
  {
    "appId": "new-app-id",
    "name": "My New App",
    "writeToken": "your-write-token",
    "publicKey": "your-public-key"
  }
  ```

### `GET /api/apps/[appId]`

Retrieves details for a specific application.

**Authentication**: JWT Bearer Token required.

**URL Parameters**:

- `appId` (string): The ID of the application.

**Returns**:

- `200 OK`:
  ```json
  {
    "appId": "your-app-id",
    "name": "My Awesome App",
    "writeToken": "your-write-token",
    "publicKey": "your-public-key",
    "createdAt": "2025-07-06T12:00:00.000Z"
  }
  ```
- `404 Not Found`: Application not found.

### `PUT /api/apps/[appId]`

Updates application information.

**Authentication**: JWT Bearer Token required.

**URL Parameters**:

- `appId` (string): The ID of the application.

**Request Body**:

```json
{
  "name": "My Updated App Name"
}
```

**Returns**:

- `200 OK`:
  ```json
  {
    "appId": "your-app-id",
    "name": "My Updated App Name"
  }
  ```
- `404 Not Found`: Application not found.

### `DELETE /api/apps/[appId]`

Deletes an application and all its data.

**Authentication**: JWT Bearer Token required.

**URL Parameters**:

- `appId` (string): The ID of the application.

**Returns**:

- `204 No Content`: Application deleted successfully.
- `404 Not Found`: Application not found.

### `POST /api/apps/[appId]/rotate-key`

Generates a new `writeToken`.

**Authentication**: JWT Bearer Token required.

**URL Parameters**:

- `appId` (string): The ID of the application.

**Returns**:

- `200 OK`:
  ```json
  {
    "writeToken": "new-write-token"
  }
  ```
- `404 Not Found`: Application not found.

---

## 3. Analytics Data Ingestion

**Base Path**: `/api/ingest`
**Authentication**: Bearer token using `writeToken`.

### `POST /api/ingest/event`

Ingests a single custom event.

**Request Body**:

```json
{
  "eventName": "user-signup",
  "eventData": {
    "plan": "premium"
  }
}
```

**Returns**:

- `202 Accepted`: Event received.

### `POST /api/ingest/error`

Ingests a single error log.

**Request Body**:

```json
{
  "errorName": "TypeError",
  "errorMessage": "Cannot read property 'x' of undefined",
  "stackTrace": "..."
}
```

**Returns**:

- `202 Accepted`: Error log received.

### `POST /api/ingest/request`

Ingests a single API request log.

**Request Body**:

```json
{
  "method": "GET",
  "path": "/api/users",
  "statusCode": 200,
  "responseTime": 150
}
```

**Returns**:

- `202 Accepted`: Request log received.

### `POST /api/ingest/metric`

Ingests custom metrics.

**Request Body**:

```json
{
  "metricName": "memoryUsage",
  "metricValue": 512
}
```

**Returns**:

- `202 Accepted`: Metric received.

---

## 4. Analytics Dashboard & Data Retrieval

**Base Path**: `/api/analytics`
**Authentication**: JWT Bearer Token required.

### `GET /api/analytics/[appId]/summary`

Gets top-line application stats.

**URL Parameters**:

- `appId` (string): The ID of the application.

**Returns**:

- `200 OK`:
  ```json
  {
    "totalRequests": 1000,
    "totalErrors": 50,
    "avgLatency": 120
  }
  ```

### `GET /api/analytics/[appId]/requests`

Fetches request logs with filters.

**URL Parameters**:

- `appId` (string): The ID of the application.

**Query Parameters**:

- `time` (string): Time range (e.g., `24h`, `7d`).
- `status` (number): HTTP status code.
- `method` (string): HTTP method.
- `path` (string): API path.

**Returns**:

- `200 OK`:
  ```json
  [
    {
      "method": "GET",
      "path": "/api/users",
      "statusCode": 200,
      "timestamp": "2025-07-06T12:00:00.000Z"
    }
  ]
  ```

### `GET /api/analytics/[appId]/errors`

Fetches error logs with filters.

**URL Parameters**:

- `appId` (string): The ID of the application.

**Query Parameters**:

- `timeRange` (string): Time range (e.g., `24h`, `7d`).
- `errorName` (string): Name of the error.

**Returns**:

- `200 OK`:
  ```json
  [
    {
      "errorName": "TypeError",
      "errorMessage": "...",
      "timestamp": "2025-07-06T12:00:00.000Z"
    }
  ]
  ```

### `GET /api/analytics/[appId]/events`

Fetches custom events with filters.

**URL Parameters**:

- `appId` (string): The ID of the application.

**Query Parameters**:

- `timeRange` (string): Time range (e.g., `24h`, `7d`).
- `eventName` (string): Name of the event.

**Returns**:

- `200 OK`:
  ```json
  [
    {
      "eventName": "user-signup",
      "eventData": { "plan": "premium" },
      "timestamp": "2025-07-06T12:00:00.000Z"
    }
  ]
  ```

---

## 5. Alerting & Webhook Management

### Alerts

**Base Path**: `/api/apps/[appId]/alerts`
**Authentication**: JWT Bearer Token required.

#### `GET /api/apps/[appId]/alerts`

Lists all configured alerts for an application.

**Returns**:

- `200 OK`:
  ```json
  [
    {
      "alertId": "alert-id",
      "condition": "errorRate > 5%",
      "channel": "email"
    }
  ]
  ```

#### `POST /api/apps/[appId]/alerts`

Creates a new alert.

**Request Body**:

```json
{
  "condition": "latency > 500ms",
  "channel": "discord"
}
```

**Returns**:

- `201 Created`:
  ```json
  {
    "alertId": "new-alert-id",
    "condition": "latency > 500ms",
    "channel": "discord"
  }
  ```

#### `PUT /api/apps/[appId]/alerts/[alertId]`

Updates an existing alert.

**Request Body**:

```json
{
  "condition": "latency > 1000ms"
}
```

**Returns**:

- `200 OK`:
  ```json
  {
    "alertId": "alert-id",
    "condition": "latency > 1000ms"
  }
  ```

#### `DELETE /api/apps/[appId]/alerts/[alertId]`

Deletes an alert.

**Returns**:

- `204 No Content`: Alert deleted successfully.

### Webhooks

**Base Path**: `/api/apps/[appId]/webhooks`
**Authentication**: JWT Bearer Token required.

#### `GET /api/apps/[appId]/webhooks`

Lists all webhooks for an application.

**Returns**:

- `200 OK`:
  ```json
  [
    {
      "webhookId": "webhook-id",
      "url": "https://discord.com/api/webhooks/..."
    }
  ]
  ```

#### `POST /api/apps/[appId]/webhooks`

Adds a new webhook endpoint.

**Request Body**:

```json
{
  "url": "https://discord.com/api/webhooks/..."
}
```

**Returns**:

- `201 Created`:
  ```json
  {
    "webhookId": "new-webhook-id",
    "url": "https://discord.com/api/webhooks/..."
  }
  ```

#### `DELETE /api/apps/[appId]/webhooks/[webhookId]`

Deletes a webhook.

**Returns**:

- `204 No Content`: Webhook deleted successfully.

---

## 6. Team Collaboration

**Base Path**: `/api/apps/[appId]/team` and `/api/invites`
**Authentication**: JWT Bearer Token required.

### `GET /api/apps/[appId]/team`

Lists all team members and their roles.

**Returns**:

- `200 OK`:
  ```json
  [
    {
      "memberId": "user-id",
      "email": "member@example.com",
      "role": "admin"
    }
  ]
  ```

### `POST /api/apps/[appId]/team/invites`

Sends a collaboration invitation.

**Request Body**:

```json
{
  "email": "new-member@example.com"
}
```

**Returns**:

- `200 OK`: Invitation sent.

### `DELETE /api/apps/[appId]/team/invites/[inviteId]`

Cancels a pending invitation.

**Returns**:

- `204 No Content`: Invitation canceled.

### `POST /api/invites/accept`

Accepts a collaboration invitation.

**Request Body**:

```json
{
  "inviteId": "your-invite-id"
}
```

**Returns**:

- `200 OK`: Invitation accepted.

### `PUT /api/apps/[appId]/team/[memberId]/role`

Changes a team member's role.

**Request Body**:

```json
{
  "role": "member"
}
```

**Returns**:

- `200 OK`: Role updated.

### `DELETE /api/apps/[appId]/team/[memberId]`

Removes a user from the team.

**Returns**:

- `204 No Content`: User removed.

---

## 7. SDK Configuration

**Base Path**: `/api/sdk`
**Authentication**: Bearer token using `writeToken`.

### `GET /api/sdk/[appId]/config`

Gets SDK configuration.

**URL Parameters**:

- `appId` (string): The ID of the application.

**Returns**:

- `200 OK`:
  ```json
  {
    "samplingRate": 1.0,
    "filters": []
  }
  ```

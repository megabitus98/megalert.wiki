***

# SMS

## `/api/v1/sms`

### `POST` (Send SMS)

**Arguments:**

- `number`: `string` _(required)_
- `body`: `string` _(required)_
- `secret`: `string` _(required)_

**Response:**

***HTTP Codes:***

- `401 Unauthorized`:
  - Secret did not match.
- `500 Internal Server Error`:
  - SMS delivery failed.
- `200 OK`:
  - SMS delivery successful.

**Summary:**

This request will send a new SMS message to a phone `number` containing the `body`. To ensure that only authorized users can use this API, you need to provide the `secret` when making the request.

### `GET` (View SMS Inbox)

**Arguments:**

- `number`: `string` _(optional)_

**Response:**

```json
[
    {
        "number": "string",
        "timestamp": "string",
        "message": "string"
    }
]
```

***HTTP Codes:***

- `200 OK`:
  - SMS inbox has been successfully retrieved.

**Summary:**

This request will retrieve all SMS messages from the Mikrotik inbox. If you want messages only from a specific number, you can provide a `number` argument to filter the messages.

---

## `/api/v1/sms/webhook`

### `POST` (Receive Webhook and Send SMS)

**Headers:**

- `Content-Type`: `application/json` _(required)_
- `phone`: `string` _(required)_
- `Authorization`: `string` _(required if `secret` not provided in body)_

**Request Body:**

A JSON payload containing the following fields:

- `msg`: `string` _(required)_
- `secret`: `string` _(required if `Authorization` header not provided)_
- Additional fields as per Uptime Kuma's webhook payload.

**Response:**

***HTTP Codes:***

- `400 Bad Request`:
  - Invalid JSON data.
  - Missing phone number header.
  - No message to send.
- `401 Unauthorized`:
  - Authorization failed (missing or incorrect).
- `500 Internal Server Error`:
  - SMS delivery failed.
- `200 OK`:
  - SMS delivery successful.

**Summary:**

This endpoint accepts webhook POST requests (e.g., from Uptime Kuma), processes the JSON payload, and sends an SMS message. The SMS content is extracted from the `msg` field in the JSON payload. The phone number to send the SMS to must be provided in the `phone` header. Authorization can be provided either via the `Authorization` header or the `secret` field in the JSON payload. This ensures that only authorized sources can trigger SMS sending through the webhook.

### **Example Request:**

**Headers:**

```
Content-Type: application/json
phone: 0726413467
Authorization: your_auth_secret
```

**Body:**

```json
{
    "heartbeat": {
        "monitorID": 31,
        "status": 0,
        "time": "2024-09-14 08:43:32.227",
        "msg": "...",
        "important": true,
        "duration": 15,
        "timezone": "Europe/Bucharest",
        "timezoneOffset": "+03:00",
        "localDateTime": "2024-09-14 11:43:32"
    },
    "monitor": {
        "id": 31,
        "name": "Camera",
        "description": null,
        "url": "https://192.168.78.1",
        "method": "GET",
        "hostname": "192.168.78.185",
        "type": "ping",
        "interval": 60
        // ... other monitor fields ...
    },
    "msg": "[Camera] [🔴 Down] PING 192.168.78.185..."
    // "secret": "your_auth_secret" // Optional if Authorization header is provided
}
```

**Example Response:**

```json
{
    "message": "SMS sent successfully"
}
```

***HTTP Code:***

- `200 OK`

**Summary:**

In this example, the webhook sends a POST request to `/api/v1/sms/webhook` with the necessary headers and JSON payload. The `phone` header specifies the recipient's phone number. The `Authorization` header contains the authorization secret. The `msg` field in the JSON body provides the content of the SMS message.

If the `Authorization` header is not provided, you can include the `secret` field in the JSON body:

**Alternative Example with `secret` in Body:**

**Headers:**

```
Content-Type: application/json
phone: 0726413467
```

**Body:**

```json
{
    "heartbeat": { /* ... */ },
    "monitor": { /* ... */ },
    "msg": "[Camera] [🔴 Down] PING 192.168.78.185...",
    "secret": "your_auth_secret"
}
```

**Error Responses:**

- **401 Unauthorized**

  ```json
  {
      "message": "Unauthorized"
  }
  ```

  Occurs when the provided `Authorization` header or `secret` does not match the expected value.

- **400 Bad Request**

  ```json
  {
      "message": "Phone number header is missing"
  }
  ```

  Occurs when the `phone` header is not provided in the request.

  ```json
  {
      "message": "No message to send"
  }
  ```

  Occurs when the `msg` field is missing or empty in the JSON payload.

**Notes:**

- **Authorization:** You must provide the correct authorization either via the `Authorization` header or the `secret` field in the JSON body. If both are provided, the `Authorization` header takes precedence.
- **Phone Number Format:** The phone number provided in the `phone` header should start with `+` followed by the country code and number. If it doesn't start with `+`, it will be added automatically.
- **Message Content:** The SMS content is taken from the `msg` field in the JSON payload. Ensure that this field contains the message you want to send.
- **Uptime Kuma Integration:** When configuring Uptime Kuma's webhook settings, include the `phone` header and the authorization method of your choice. Customize the JSON payload template to include the necessary fields.

---

# Summary

The `/api/v1/sms/webhook` endpoint allows external services like Uptime Kuma to trigger SMS notifications by sending a POST request with the appropriate headers and JSON payload.
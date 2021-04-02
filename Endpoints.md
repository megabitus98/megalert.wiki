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
  - secret did not match
- `500 Internal Server Error`: 
  - sms delivery failed 
- `200 OK`: 
  - sms delivery successful

**Summary:**

This request will send a new sms message to a phone `number` containing the `body`. To make sure that only authorized people use this API, you need to send the `secret` when called.

### `GET` (View SMS Inbox)

**Arguments:**

- `number`: `string` _(optional)_

**Response:**

```
[
	{
		"number": string,
		"timestamp": string,
		"message": string
	}
]
```

***HTTP Codes:***

- `200 OK`: 
  - sms inbox has been successfully retrieved

**Summary:**

This request will get all the sms messages from the mikrotik inbox. In case you want only from a specific number, you can provide a `phone` argument that will filter the messages

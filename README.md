# PAYable – Manual Fetch of Merchant Notification Details

---

## Required details

Grab from the returnUrl:

| Parameter | Required |
|-----------|----------|
| **uid** | Yes |
| **statusIndicator** | Yes |

---

## Return URL format (query parameters)

To the return URL that has been set, PAYable appends `uid` and `statusIndicator` as query params.

```
https://yoursite.com/your-page/?uid={uid}&statusIndicator={statusIndicator}
```

**Example:**
```
https://yoursite.com/order-complete/?uid=abc123xyz&statusIndicator=XYZ789
```

---

## Check Status API

**Endpoints:**
- **Production:** `https://ipgpayment.payable.lk/ipg/pro/check-status`
- **Sandbox:** `https://sandboxipgpayment.payable.lk/ipg/sandbox/check-status`

**Request:** `POST` with JSON body:
```json
{
  "uid": "your-transaction-uid",
  "statusIndicator": "your-status-indicator"
}
```

**Response:** Payment/order notification data.

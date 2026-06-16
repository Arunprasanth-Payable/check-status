# PAYable – Manual Fetch of Merchant Notification Details

---

## Required details

Grab from the `returnUrl` or the `notifyUrl`:

| Parameter | Required |
|-----------|----------|
| **uid** | Yes |
| **statusIndicator** | Optional |

---

## Return URL format (query parameters)

To the return URL or the notify URL that has been set, PAYable appends `uid` and `statusIndicator` as query parameters.

```
# Return URL
https://yoursite.com/your-page?uid={uid}&statusIndicator={statusIndicator}
```

```
# Notify URL
https://your-api.com/your-endpoint?uid={uid}&statusIndicator={statusIndicator}
```

**Example:**

```
# Return URL
https://yoursite.com/order-complete?uid=abc123xyz&statusIndicator=XYZ789
```

```
# Notify URL
https://your-api.com/webhook?uid=abc123xyz&statusIndicator=XYZ789
```

---

## Check Status API

**Endpoints:**
- **Production:** `https://ipgpayment.payable.lk/ipg/pro/check-status`
- **Sandbox:** `https://sandboxipgpayment.payable.lk/ipg/sandbox/check-status`
- **QA:** `https://payable-ipg-dev.web.app/ipg/qa/check-status`
- **Dev:** `https://payable-ipg-qa.web.app/ipg/dev/check-status`

**Request:** `POST` with JSON body:
```json
{
  "uid": "your-transaction-uid",
  "statusIndicator": "your-status-indicator"
}
```

**Response:** Payment/order notification data.

**Example:**
```
{
    "status": 200,
    "data": {
        "merchantKey": "XXXXXXXXXXXXXXXX",
        "statusCode": 1,
        "payableTransactionId": "xxxxxxxx-xxxx-xxxx-xxxxx-xxxxxxxxxxxx",
        "paymentMethod": 1,
        "payableOrderId": "xxx-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "invoiceNo": "Inv0001",
        "payableAmount": "10.00",
        "payableCurrency": "LKR",
        "statusMessage": "SUCCESS",
        "paymentType": 1,
        "paymentScheme": "VISA",
        "cardHolderName": "Name",
        "cardNumber": "xxxxxxxxxxxxxxxx",
        "paymentId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "custom1": "",
        "custom2": "",
        "checkValue": "CHECKVALUE"
    }
}
```

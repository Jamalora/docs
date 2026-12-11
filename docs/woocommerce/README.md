# WooCommerce APIs Documentation

## Quick Start

**Base URL:** `https://api.mofavo.com`

**Available API:**
- **Stock API** (`POST /woocommerce/stock`) - Get product stock quantities

## Table of Contents

1. [Quick Start](#quick-start)
2. [Authentication](#authentication)
3. [Stock API](#stock-api)
4. [Common Error Responses](#common-error-responses)
5. [Support](#support)

## Authentication

All requests require two things:

### 1. JWT Bearer Token

Include in the `Authorization` header:
```
Authorization: Bearer <your-jwt-token>
```

### 2. Request Signature

Include in the `x-mofavo-signature` header:
```
x-mofavo-signature: <base64-encoded-signature>
```

**Create a signature using HMAC-SHA256 (don’t forget to use your real secret key in `<your-secret-key>`). The result should be encoded as a `base64` string:**
```javascript
const crypto = require('crypto');
const signature = crypto
  .createHmac('sha256', '<your-secret-key>')
  .update(JSON.stringify(requestBody), 'utf8')
  .digest('base64');
```

### Required Headers

| Header | Value |
|--------|-------|
| `Authorization` | `Bearer <your-jwt-token>` |
| `x-mofavo-signature` | `<base64-encoded-signature>` |
| `Content-Type` | `application/json` |

## Stock API

**Endpoint:** `POST /woocommerce/stock`

Get stock quantities for products by their reference codes.

### Request
**Note:** Replace `product-ref-1` and `product-ref-2` with your actual product reference codes.
```json
{
  "refs": ["product-ref-1", "product-ref-2"]
}
```



### Response

```json
{
  "success": true,
  "products": [
    {
      "ref": "product-ref-1",
      "quantity": 10
    },
    {
      "ref": "product-ref-2",
      "quantity": 5
    }
  ]
}
```

**Note:** Only products that match the refs AND belong to your merchant will be returned.

### Example

```bash
curl -X POST https://api.mofavo.com/woocommerce/stock \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <your-jwt-token>" \
  -H "x-mofavo-signature: <base64-encoded-signature>" \
  -d '{"refs": ["product-ref-1", "product-ref-2"]}'
```

## Common Error Responses

The Stock API returns these error responses:

| Status | Error | Description |
|--------|-------|-------------|
| 400 | `Invalid request payload` | Missing `refs` field or invalid format |
| 401 | `Missing or invalid Authorization header` | Authorization header missing or malformed |
| 401 | `Invalid token` | JWT token is malformed or cannot be verified |
| 401 | `Invalid token payload` | Token missing required fields (`merchantId` or `jti`) |
| 401 | `Token revoked or not found` | Token doesn't exist, is inactive, or revoked |
| 401 | `Invalid signature` | Request signature doesn't match payload |
| 404 | `Product not found` | No items found matching the refs |
| 500 | `Internal server error` | Unexpected server error |

**Error Response Format:**
```json
{
  "success": false,
  "error": "Error message"
}
```

Or for authorization errors:
```json
{
  "message": "Error message"
}
```

## Support

For issues or questions, please contact your API administrator or refer to the internal documentation.

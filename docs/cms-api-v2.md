# Mofavo e-commerce API v2

The API that e-commerce sites and CMS integrations use to create orders and read order status
and stock. Same request bodies and success responses as v1 (`api.mofavo.com`). Every route
requires an API key, a timestamp, a signature that covers the timestamp, the route and the body,
and the merchant's token; `create_order` also requires an `Idempotency-Key`. v1 keeps working
until every client has moved; Mofavo will tell you the date it stops.

| | Base URL |
|---|---|
| Staging | `https://staging.external-api.mofavo.com` |
| Production | `https://external-api.mofavo.com` |

| v2 route | Replaces (v1) |
|---|---|
| `POST /create_order` | `POST https://api.mofavo.com/external` |
| `POST /order_status` | `POST https://api.mofavo.com/woocommerce/status` |
| `POST /product_stock` | `POST https://api.mofavo.com/woocommerce/stock` |
| `POST /auth_check` | — (checks your key, timestamp and signature only, and echoes the body: use it to test your signing) |

## Authentication

Every v2 route checks, in this order, and answers the first failure:

| Header | What it is | Where it comes from |
|---|---|---|
| `x-mofavo-api-key` | Your application's key | Given by Mofavo with its secret (one per application, or per shop) |
| `x-mofavo-timestamp` | When you signed, as **Unix time in seconds** (`1764849600`; not milliseconds) | Computed per request |
| `Idempotency-Key` | **Required on `create_order`**, optional elsewhere. 1–100 characters of `A-Z a-z 0-9 - _`. Use a UUID. | You choose it, once per order |
| `x-mofavo-signature` | Base64 HMAC-SHA256 of the **signed string** below, keyed with your application's secret | Computed per request |
| `Authorization: Bearer <token>` | The merchant (store) you act for | The merchant's API token, given by Mofavo |

`auth_check` checks the first four, so you can test your signing before you have a token.

A request is refused if its timestamp is more than **5 minutes** from our clock, in either
direction, so a captured request can't be replayed later. Keep your server's clock accurate.

### Errors

| Status | `error` | When |
|---|---|---|
| 403 | `Missing API key` | No `x-mofavo-api-key` |
| 403 | `Invalid API key` | Unknown or inactive key |
| 401 | `Missing timestamp` | No `x-mofavo-timestamp` |
| 401 | `Invalid timestamp: Unix time in seconds` | Not whole seconds: milliseconds (13 digits), a decimal, a sign or spaces |
| 400 | `Invalid Idempotency-Key` | Longer than 100 characters, or characters outside `A-Z a-z 0-9 - _` |
| 401 | `Invalid signature` | No `x-mofavo-signature` |
| 401 | `Invalid signature` | The signature doesn't match what we compute: wrong secret, a hex digest, a body re-serialized after signing, or a timestamp, route or `Idempotency-Key` that differs from the signed one |
| 401 | `Request expired: timestamp must be within 5 minutes of now` | The signature is right but the timestamp is more than 5 minutes old or ahead: check your clock |
| 401 | `Missing or invalid Authorization header` | No `Bearer` token |
| 401 | `Invalid token` | Not a token we issued, or claims missing |
| 401 | `Token revoked or not found` | Revoked, or not a token of that merchant |
| 500 | `Misconfigured service` | A problem on our side: contact Mofavo |
| 500 | `internal_error` | A problem on our side: retry later or contact Mofavo |

Auth errors answer `{ "error": "<message>" }` (`auth_check` answers `{ "ok": false, "error": "<message>" }`).
We check the signature before the timestamp's age, so `Request expired` always means your
signature was correct and only your clock (or a replayed request) is off.

### Signing

The signature covers **when**, **where** and **what** you send, so it can't be reused for another
moment, route or body. Sign this string, byte for byte:

```
<timestamp>.<METHOD> <path>.<Idempotency-Key, or nothing>.<exact body>
```

- `timestamp`: the `x-mofavo-timestamp` value, exactly as you send it.
- `METHOD <path>`: the route you call: `POST /create_order`, `POST /order_status`,
  `POST /product_stock` or `POST /auth_check`. A space between the method and the path; no host.
- `Idempotency-Key`: the header's value; nothing between the two dots when you send none.
- `exact body`: the bytes you send. Serialize once, sign that string, send that string.

Example for `create_order` (the key is `3f2c9a1e-0b7d-4c55-9a8e-6f1d2b7c4e90`):

```
1764849600.POST /create_order.3f2c9a1e-0b7d-4c55-9a8e-6f1d2b7c4e90.{"data":{"status":"draft",…}}
```

and for `order_status`, which sends no key: `1764849600.POST /order_status..{"refs":["1001"]}`.

```js
// Node.js
const body = JSON.stringify(payload);
const timestamp = Math.floor(Date.now() / 1000).toString();   // seconds, not milliseconds
const idempotencyKey = crypto.randomUUID();                    // once per order
const signature = crypto
  .createHmac("sha256", apiSecret)
  .update(`${timestamp}.POST /create_order.${idempotencyKey}.${body}`, "utf8")
  .digest("base64");
await fetch(`${baseUrl}/create_order`, {
  method: "POST",
  headers: {
    "content-type": "application/json",
    "x-mofavo-api-key": apiKey,
    "x-mofavo-timestamp": timestamp,
    "idempotency-key": idempotencyKey,
    "x-mofavo-signature": signature,
    authorization: `Bearer ${merchantToken}`,
  },
  body,
});
```

```php
// PHP (e.g. a WooCommerce plugin)
$body = wp_json_encode($payload);
$timestamp = (string) time();                       // seconds
$key = wp_generate_uuid4();                         // once per order
$signature = base64_encode(hash_hmac('sha256', "$timestamp.POST /create_order.$key.$body", $api_secret, true)); // raw bytes, then Base64
wp_remote_post("$base_url/create_order", [
  'headers' => [
    'Content-Type' => 'application/json',
    'x-mofavo-api-key' => $api_key,
    'x-mofavo-timestamp' => $timestamp,
    'Idempotency-Key' => $key,
    'x-mofavo-signature' => $signature,
    'Authorization' => "Bearer $merchant_token",
  ],
  'body' => $body,
]);
```

```bash
# Shell (leave KEY empty for a route that sends no Idempotency-Key)
TS=$(date +%s)
printf '%s.%s.%s.%s' "$TS" "POST /create_order" "$KEY" "$BODY" | openssl dgst -sha256 -hmac "$CLIENT_API_SECRET" -binary | base64
```

## Routes

### `POST /create_order`

```json
{
  "data": {
    "status": "draft",
    "customer": { "name": "Amal", "phone": "20123456", "address": "12 Rue X", "city": "Tunis", "state": "Tunis" },
    "cart": [{ "name": "Shirt", "quantity": 2, "pricePerUnit": 30 }],
    "total": { "totalPrice": 60 }
  }
}
```

- `status`: `draft`, `readyForPackaging` or `readyForPickUp`. `city`, `state` optional.
- `cart`: at least one item; `quantity` a whole number > 0, `pricePerUnit` ≥ 0. Numbers may be
  strings (`"1,200"` → 1200), as in v1.
- The order is created for the token's sender and merchant. A non-draft order needs a token
  that carries a contract.
- **`Idempotency-Key` is required.** It names the order: the same key never creates a second
  order for the same shop. Use a new UUID for every new order.
- **To retry** (a timeout, a dropped connection): send the same order with the **same
  `Idempotency-Key`**, a **new timestamp** and a **new signature**. You get `201` with the
  original `id` and nothing is created twice. "Same order" means the same content: key order
  and spacing in the JSON don't matter.
- The same key with a **different** order is refused (`422`, below), with the original `id`.

| Status | Body |
|---|---|
| 201 | `{ "id": 1001 }`. The same `id` again when you retry with the same key and the same order |
| 400 | `{ "error": "Invalid payload", "issues": [{ "path": "data.cart", "message": "…" }] }` |
| 400 | `{ "error": "bad sender" }`: the token's sender doesn't exist |
| 400 | `{ "error": "Missing Idempotency-Key" }` |
| 401 | `{ "error": "Invalid token payload" }`: the sender isn't the token's merchant's, or a non-draft order with a token without a contract |
| 422 | `{ "error": "Idempotency-Key already used with a different body", "id": 1001 }`: that key already made order `1001`, from a different order |

### `POST /order_status`

Body `{ "source": "shopify", "refs": ["#1001", "1002"] }`.

- `source`: `"woocommerce"` (the default, when `source` is absent) or `"shopify"`. Anything
  else, including `null` or another case (`"Shopify"`), is a 400.
- `refs`: your order references in that channel: WooCommerce order references, or Shopify
  order numbers. For Shopify a leading `#` is dropped, so `"#1001"` and `"1001"` are the same.
  An order you created from a Shopify **draft** is found by the draft's name (`"#D9755"`), not
  by the order number Shopify gives it once completed. Abandoned checkouts are never returned.
- Only **your** orders come back: the order must be your merchant's **and** come from one of
  your shops. Anything else is left out, exactly like a ref that doesn't exist.

| Status | Body |
|---|---|
| 200 | `{ "success": true, "orders": [{ "ref": "1002", "status": "delivered", "finalDestination": "primaryRecipient" }] }`. Refs that aren't yours are absent; none → `orders: []` |
| 400 | `{ "success": false, "error": "Invalid request payload" }`: `refs` isn't a list of strings, or `source` isn't one of the two values |

**The same ref in two shops.** Shop order numbers restart per shop, so `1001` can exist in two
of your shops. Then each of those results also has a `shop`, and only those:

```json
{ "ref": "1001", "status": "delivered", "finalDestination": "primaryRecipient",
  "shop": { "id": 12, "name": "Shop X", "domain": "shop-x.myshopify.com" } },
{ "ref": "1001", "status": "inTransit", "finalDestination": "primaryRecipient",
  "shop": { "id": 15, "name": "Shop Y", "domain": "shop-y.myshopify.com" } }
```

`shop.id` is the shop's id at Mofavo, `name` its name, `domain` its Shopify domain (`null` for
WooCommerce). A ref found in only one shop has no `shop`, so treat it as optional. The
`ref` is the stored one (`"1001"`, even when you asked for `"#1001"`).

### `POST /product_stock`

Body `{ "refs": ["SKU-1"] }` (product references). Shopify merchants: your Shopify variant
SKUs are your Mofavo product references (Mofavo's Shopify import and stock export keep them
equal), so send the SKUs. A variant that had no SKU in Shopify got a reference generated by
Mofavo; find it in your Mofavo product list.

| Status | Body |
|---|---|
| 200 | `{ "success": true, "products": [{ "ref": "SKU-1", "quantity": 7 }] }`: `quantity` is available stock (quantity minus reserved). A product deactivated in Mofavo still comes back, with `"deactivated": true`; active products have no `deactivated` |
| 404 | `{ "success": false, "error": "Product not found" }`: none of the refs is the merchant's |
| 400 | `{ "success": false, "error": "Invalid request payload" }` |

## Moving from v1

| You call today | Change |
|---|---|
| `POST /external` | The URL (`https://external-api.mofavo.com/create_order`) and your **signing code**: add `x-mofavo-timestamp` and an `Idempotency-Key`, and sign `<timestamp>.POST /create_order.<key>.<body>` instead of the body alone. Your key, secret and token stay the same. |
| `POST /woocommerce/status`, `/woocommerce/stock` | The URLs (`/order_status`, `/product_stock`), and your shop's own API key and secret, which Mofavo gives you: send the key in `x-mofavo-api-key` and sign each request with that secret and the new signed string (see [Signing](#signing)). Your merchant token stays the same. |

What else is new in v2:

1. A missing or unknown API key is **403**.
2. A server error answers `{ "error": "internal_error" }`.
3. `order_status` can also look up Shopify orders (`"source": "shopify"`). A ref found in two of
   your shops names each `shop`.
4. `product_stock` marks a deactivated product with `"deactivated": true`.
5. Every request carries `x-mofavo-timestamp`, and the signature covers the timestamp, the route
   and the body (v1: the body only), so a captured request can't be replayed after 5 minutes.
6. `create_order` requires an `Idempotency-Key`: a retry returns the original order instead of a
   second one (v1 created a duplicate).
7. Every error answers `{ "error": "<message>" }`. v1 `/external` answered `{ "message": … }` for a
   missing or invalid token. A body that isn't JSON is a `400`, not a `500`.
8. Use a token Mofavo issued to you: a token that Mofavo's system doesn't know is refused.

# Update Merchant — Partner API

[← Back to Livra integration guide](README.md)

This page is for **delivery partners**. It explains one endpoint: `POST /update_merchant`,
which updates a merchant you created with [Create Merchant](README.md#create-merchant):
its information, its sender, its contract (fees, sous-contrats per size, 3% retenue), its
pickup depot and driver, and its settlement days.

You send **the same body as Create Merchant**, plus the `merchantId` Create Merchant
returned. Each part (`merchant`, `sender`, `contract`, `pickup`, `settlementDays`) is
optional: **only the parts you send are updated**, the others are not touched.

> **Action needed: merchants you created before `pickup` existed.** Those merchants have
> **no pickup depot and no pickup driver**, so **their orders get no pickup mission**. Call
> Update Merchant once for each of them with only `merchantId` and `pickup`
> ([example](#set-the-pickup-of-an-existing-merchant)). Their next orders then get a pickup
> mission; orders already created are not changed.

## Contents

- [1. What you need before you start](#1-what-you-need-before-you-start)
- [2. The request](#2-the-request)
- [3. What each part updates](#3-what-each-part-updates)
- [Set the pickup of an existing merchant](#set-the-pickup-of-an-existing-merchant)
- [4. How to build `x-signature`](#4-how-to-build-x-signature)
- [5. Copy-paste example](#5-copy-paste-example)
- [6. The success response](#6-the-success-response)
- [7. Every error, and what to do about it](#7-every-error-and-what-to-do-about-it)
- [8. Checklist before you go live](#8-checklist-before-you-go-live)

## 1. What you need before you start

- Your **delivery partner API key and secret**: the ones you use for the other partner APIs
  (Merchant Settlement, Last Mile…). Staging has its own key and secret (ask
  `ops@mofavo.com`). Your production key doesn't work on staging, and your staging key
  doesn't work in production.
- The **`merchantId`** of the merchant, as Create Merchant returned it.

> **You do not send your partner id to choose the merchant.** We read it from your API key.
> You can only ever update **your own** merchants: merchants with an **active** or a
> **paused** contract with you (see [Paused contract](#paused-contract)).

## 2. The request

- **URL (production):** `https://livra.mofavo.com/update_merchant`
- **URL (staging, for testing):** `https://staging.livra.mofavo.com/update_merchant`
- **Method:** `POST`

### Headers

```
Content-Type: application/json
x-api-key: <your api key>
x-signature: <see section 4>
```

### Body

```json
{
  "merchantId": 123,
  "merchant": {
    "name": "Example Merchant LLC",
    "state": "Tunis",
    "city": "Tunis",
    "street": "Example Street 1",
    "phoneNumber": "+21620000000",
    "zipcode": "1000",
    "TRN": "1234567A",
    "CIN": "01234567"
  },
  "sender": {
    "name": "Example Sender LLC",
    "state": "Tunis",
    "city": "Tunis",
    "street": "Example Street 2",
    "phoneNumber": "+21620000001"
  },
  "contract": {
    "deliveryPartnerId": 77,
    "deliveryFee": 7.5,
    "exchangeFee": 5,
    "cancellationFee": 4,
    "hasRetenue": true,
    "sizeFees": {
      "large": { "deliveryFee": 10.5, "exchangeFee": 8, "cancellationFee": 4 }
    }
  },
  "pickup": { "depotId": 12, "driverId": 345 },
  "settlementDays": ["MONDAY", "THURSDAY"]
}
```

| Field | Required | What it is |
|---|---|---|
| `merchantId` | yes | The merchant to update: the id Create Merchant returned. |
| `merchant` | no | The merchant's information. Same fields and rules as Create Merchant. |
| `sender` | no | The merchant's sender. Same fields and rules as Create Merchant. |
| `contract` | no | Your contract with the merchant. Same fields and rules as Create Merchant, plus `hasRetenue`. |
| `pickup` | no | The depot and driver of the merchant's pickups: `{ "depotId", "driverId" }`. |
| `settlementDays` | no | The days you settle this merchant, e.g. `["MONDAY", "THURSDAY"]`. |

Send **at least one** of `merchant`, `sender`, `contract`, `pickup` and `settlementDays`.

## 3. What each part updates

**Each part you send is checked exactly like in Create Merchant** (same required fields,
same CIN format, non-negative fees, allowed sizes) and gets the same error messages. A part
you send must be complete: to change one fee, send the whole `contract` part.

### `merchant`

- Replaces the merchant's information with the one you send.
- `TRN` and `CIN`: one you **leave out keeps its current value**; one you send as `null` is
  **cleared**. As in Create Merchant, the part must contain at least one of them.
- A **new** TRN or CIN that another merchant already uses is refused
  (`merchant_trn_already_exists`, `merchant_cin_already_exists`).

### `sender`

- Updates the sender created with the merchant.

### `contract`

- `deliveryPartnerId` must be **your** delivery partner id.
- The main fees (`deliveryFee`, `exchangeFee`, `cancellationFee`) are replaced by the ones
  you send.
- `sizeFees`: each size you send (`medium`, `large`, `extra_large`) is updated, or added when
  the contract has no price for it yet. **A size you leave out keeps its price.**
- **A fee change only applies to orders created from now on.** Orders created before keep
  the price they were created with. Sending the same fees again changes nothing.
- `hasRetenue`: whether the 3% retenue à la source applies to this merchant's orders. It is
  not a fee: it can be changed on a paused contract too.

| `hasRetenue` | Effect |
|---|---|
| `true` | The 3% retenue applies. |
| `false` | No retenue. |
| `null` | Decided automatically: the retenue applies when the merchant has no matricule fiscal (a TRN with letters, such as `1935742/N/N/M/000`). |
| left out | Unchanged. |
| anything else (`"yes"`, `"true"`, `1`) | Refused with a **400**. |

#### Paused contract

A contract can be **paused** (from the Contracts page, by your admin). While it is paused:

- `merchant`, `sender`, `pickup` and `settlementDays` are updated as usual.
- **`update_merchant` never reactivates the contract.** Only your admin does, from the
  Contracts page. The contract's status is not something this API changes.
- **The fees are frozen.** Sending the **same** fees again is accepted and changes nothing.
  Changing any fee (`deliveryFee`, `exchangeFee`, `cancellationFee`, or the price of a size in
  `sizeFees`) is refused with **400** `contract_paused`, and **nothing at all is changed**,
  not even the other parts of the same request. Reactivate the contract first, then send the
  new fees.
- The merchant cannot confirm new orders on a paused contract, and creating an order for it
  with [Create Order](README.md#create-order) is refused with `no_active_contract`.

### `pickup`

- `depotId` and `driverId` are **both required**: your Mofavo depot and driver ids, the
  same ids as in the other partner APIs.
- The depot must be **yours**. The driver must be **yours and active**. Otherwise:
  `pickup_depot_not_found` / `pickup_driver_not_found`.
- **Only new orders use it.** Each order created from now on gets a pickup mission for this
  driver, to this depot. Orders already created keep their current pickup mission (or none).
- It can't be removed through the API.

### `settlementDays`

- A list of distinct weekdays: `MONDAY`, `TUESDAY`, `WEDNESDAY`, `THURSDAY`, `FRIDAY`,
  `SATURDAY`, `SUNDAY` (upper case).
- `[]` clears the days.
- It only says which days you plan to settle this merchant; nothing is settled
  automatically.

**Everything is saved together.** If one part is refused, nothing is changed, not even the
parts that were valid.

### Set the pickup of an existing merchant

Send only `merchantId` and `pickup`; the merchant's information, sender and fees are not
touched:

```json
{ "merchantId": 123, "pickup": { "depotId": 12, "driverId": 345 } }
```

Do it for **every merchant you created before `pickup` existed**: until then, their orders
get no pickup mission. Calling it again with the same values changes nothing.

## 4. How to build `x-signature`

`x-signature` is an HMAC-SHA256 of the **request body**, keyed with your **API secret**,
written as lowercase hex (`sha256=<hex>` is also accepted).

```
x-signature = HMAC_SHA256( raw request body , apiSecret )  →  lowercase hex
```

Sign the **exact bytes you send**: build the JSON string once, sign that string, and send
that same string as the body.

## 5. Copy-paste example

Change only the contract's fees and the retenue:

```bash
API_KEY="your-api-key"
API_SECRET="your-api-secret"
BODY='{"merchantId":123,"contract":{"deliveryPartnerId":77,"deliveryFee":7.5,"exchangeFee":5,"cancellationFee":4,"hasRetenue":true}}'
SIGNATURE=$(printf '%s' "$BODY" | openssl dgst -sha256 -hmac "$API_SECRET" -hex | sed 's/^.* //')

curl -s -X POST "https://livra.mofavo.com/update_merchant" \
  -H "Content-Type: application/json" \
  -H "x-api-key: $API_KEY" \
  -H "x-signature: $SIGNATURE" \
  --data "$BODY"
```

## 6. The success response

**200**

```json
{ "merchantId": 123 }
```

## 7. Every error, and what to do about it

Every error is `{ "ok": false, "error": "<code or message>" }`. Nothing is changed.

| Status | `error` | What it means | What to do |
|---|---|---|---|
| 400 | a sentence, e.g. `Invalid field in contract: hasRetenue (must be true, false or null)` | A field is missing or wrong. Same messages as Create Merchant. | Fix the field named in the message. |
| 400 | `Nothing to update: send at least one of merchant, sender, contract, pickup or settlementDays` | Only `merchantId` was sent. | Send the part you want to change. |
| 400 | `Missing or invalid field in pickup: driverId (must be a positive integer)` (or `depotId`) | An id is missing or not a positive whole number. | Send both ids, as numbers. |
| 400 | `Invalid field: settlementDays (must be a list of distinct weekdays: MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY)` | A day is misspelled, in lower case or repeated. | Send upper-case weekday names, each once. |
| 400 | `pickup_depot_not_found` | No such depot, or it isn't yours. | Use one of your depot ids. |
| 400 | `pickup_driver_not_found` | No such driver, it isn't yours, or it is not active. | Use one of your active drivers. |
| 400 | `merchantId must be a positive integer` | `merchantId` is missing or not a number. | Send the id Create Merchant returned, as a number. |
| 400 | `merchant_trn_already_exists` / `merchant_cin_already_exists` | Another merchant already uses this new TRN / CIN. | Check the value with the merchant. |
| 400 | `contract_partner_mismatch` | `contract.deliveryPartnerId` is not your partner id. | Send your own partner id. |
| 400 | `contract_paused` | The merchant's contract is paused and the `contract` part changes a fee. Nothing was changed. | Ask your admin to reactivate the contract, then send the new fees. Sending the same fees again is accepted. |
| 401 | `Missing authentication headers` / `Invalid api key` / `Invalid signature` | Authentication failed. | Check the key, and sign the exact body you send (section 4). |
| 403 | `partner_scope_not_configured` | This key is not linked to a delivery partner. | Use your delivery partner key, or ask `ops@mofavo.com`. |
| 404 | `merchant_not_found` | No such merchant, or it has no active or paused contract with you. | Check `merchantId`. |
| 500 | `internal_error` | Our side failed. Nothing was changed. | Retry later; contact us if it persists. |

On staging, use your staging key and secret and `https://staging.livra.mofavo.com/update_merchant`.

Sending the same update twice is safe: the second call changes nothing.

## 8. Checklist before you go live

- [ ] Update one part at a time on staging (`merchant`, then `sender`, then `contract`) and
      check the other parts did not change.
- [ ] Change a fee, then create an order: it uses the new price; an order created before
      keeps the old one.
- [ ] Try `hasRetenue` `true`, `false`, `null`, and leave it out.
- [ ] On a merchant whose contract is paused: update `pickup` (it works), send the same fees
      (accepted), then change a fee (**400** `contract_paused`, nothing changed).
- [ ] Set `pickup` on a merchant, create an order: it gets a pickup mission to that driver
      and depot.
- [ ] Set `pickup` on **every merchant you created before** (section
      [Set the pickup of an existing merchant](#set-the-pickup-of-an-existing-merchant)).
- [ ] Handle every error in section 7, especially the 400 messages (show them to your user).

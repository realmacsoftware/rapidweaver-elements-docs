---
description: Sell your packs on your own website and deliver them with Elements voucher codes
---

# Order API

You can sell your packs on your own website, with any payment provider: FastSpring, PayPal, Cartloom, Paddle, Stripe, or your own checkout. The Order API connects that sale to Elements.

When a payment succeeds, your server makes one call to record the order. Elements replies with a voucher code. You give that code to the buyer, and they redeem it in Elements to unlock the pack. If you refund the sale, one more call cancels the voucher, or removes the pack from the buyer's account if they have already redeemed it.

## How it works

1. You set a **Buy URL** on your pack. The **Buy** button in the Elements Store opens that page in the buyer's web browser.
2. The buyer pays on your website.
3. Your server calls `POST /orders`. The response contains a voucher code.
4. You send the code to the buyer, for example on the receipt page and in the order email.
5. The buyer redeems the code in Elements, and the pack is added to their account.

For a refund, your server calls `POST /orders/refund` with the same order ID.

## Before you start

### Set your Buy URL

1. Open **Elements Cloud** in Elements and choose **Dev Packs** in the sidebar.
2. Select your pack.
3. Enter the page where customers buy it in **Buy URL**. It must start with `https://`.
4. Submit your changes. Like other listing changes, the Buy URL goes live once the update is approved.

### Create an API key

An API key lets your server record orders for your packs.

1. Open **Elements Cloud** and choose **Account** in the sidebar.
2. Scroll to **API Keys**.
3. Enter a name for the key, for example `Website orders`, and click **Create API Key**.
4. Copy the key. It starts with `eok_`. The full key is shown only once.

Keep the key secret. Use it only from your server, never in a web page, in browser JavaScript, or anywhere a customer can see it. You can have up to 10 keys. To revoke one, click its trash icon. Revoking is immediate: any request that still uses the key gets `401 unauthorized`.

A key can only record orders for packs you own. If an order includes a pack that is unknown or belongs to someone else, the whole order is rejected and nothing is stored.

### Find your Product ID and version

Each item in an order is a Product ID plus a version number. In **Dev Packs**, select your pack and copy **Product ID** and **Version No.** The public catalogue lists the same values: [https://store.elementsapp.cloud/catalog.json](https://store.elementsapp.cloud/catalog.json). See [Store API & Deep Linking](store-api-and-deep-linking.md).

## Calling the API

|                |                                     |
| -------------- | ----------------------------------- |
| Base URL       | `https://api.elementsapp.cloud/v1`  |
| Authentication | Header `x-api-key: eok_…`           |
| Body           | JSON, with `Content-Type: application/json` |
| Rate limit     | 10 requests per second, bursts of 20. Above that you get **429**. |

There are two calls: one to record an order and one to refund it.

## Record an order

`POST /orders`

```bash
curl -X POST "https://api.elementsapp.cloud/v1/orders" \
  -H "Content-Type: application/json" \
  -H "x-api-key: eok_your_key" \
  -d '{
    "provider": "paypal",
    "externalOrderId": "ORDER-10042",
    "buyer": { "email": "buyer@example.com" },
    "items": [
      { "packId": "com.example.gallery", "version": 1, "amount": 2900, "currency": "USD" }
    ]
  }'
```

| Field | Rules |
| --- | --- |
| `provider` | A short name for your sales system, for example `fastspring`, `paypal`, or `cartloom`. Lowercase letters, digits, and hyphens, starting with a letter or digit, up to 32 characters. `admin` and `developer` are reserved. |
| `externalOrderId` | Your order ID, usually the one from your payment provider. 1–128 characters from `A–Z`, `a–z`, `0–9`, `.`, `_`, `:`, `-`. It only needs to be unique among your own orders for that `provider`. Use the same ID if you send the order again, and to refund it. |
| `buyer.email` | The buyer's email address. Kept for support. The voucher can be redeemed into any Elements account. |
| `items` | 1–20 items. The same pack and version cannot appear twice. |
| `items[].packId` | The pack's Product ID. |
| `items[].version` | The pack's version number, 1 or higher. |
| `items[].amount` | The price paid, as a whole number in the currency's smallest unit: `2900` is $29.00. Use `0` for a free copy. Used for reporting only. |
| `items[].currency` | Three-letter currency code, for example `USD` or `EUR`. |
| `invoiceUrl` | Optional. A link to the invoice or receipt, starting with `https://`, up to 2048 characters. |
| `source` | Optional note for your records, up to 500 characters. |
| `test` | Optional. `true` checks the order without storing anything and returns no voucher code. |

A successful call returns **200**:

```json
{
  "status": "recorded",
  "orderId": "paypal:ORDER-10042",
  "voucherCode": "ABCD-EFGH-JKMN-PQRS",
  "items": [{ "packId": "com.example.gallery", "version": 1 }]
}
```

`voucherCode` is 16 characters in groups of four. Elements does not email the buyer, so send it yourself. `orderId` is `provider` and `externalOrderId` joined with a colon.

All the packs in one order share one voucher and are refunded together. To be able to refund packs separately, record each pack as its own order.

### Retries are safe

If you send the same `provider` and `externalOrderId` again, nothing new is created. The response is **200** with the original body, including the same voucher code, and `"status": "duplicate"`. So if a request times out, or your provider calls your server twice, send it again.

## Give the buyer their code

Show the code on your receipt page and include it in your order email, with a short note on how to redeem it. A redeem link opens Elements with the code already filled in:

```
elementsapp://redeemVoucher/ABCD-EFGH-JKMN-PQRS
```

For example:

> Thanks for your purchase. Your voucher code is **ABCD-EFGH-JKMN-PQRS**.
>
> To add the pack to Elements, click this link: elementsapp://redeemVoucher/ABCD-EFGH-JKMN-PQRS. Or open the Store in Elements, click the ticket button (Redeem Voucher), and enter the code.

## Refund an order

`POST /orders/refund`

```bash
curl -X POST "https://api.elementsapp.cloud/v1/orders/refund" \
  -H "Content-Type: application/json" \
  -H "x-api-key: eok_your_key" \
  -d '{ "provider": "paypal", "externalOrderId": "ORDER-10042" }'
```

A refund always covers the whole order. Partial refunds aren't supported, so if you want to refund packs separately, record each pack as its own order.

| Status | Body | Meaning |
| --- | --- | --- |
| 200 | `{ "status": "refunded", "orderId": "…", "claimsRemoved": [], "revoked": [] }` | The voucher hadn't been redeemed. It can no longer be used. |
| 200 | `{ "status": "refunded", "orderId": "…", "claimsRemoved": [ … ], "revoked": [ … ] }` | The voucher had been redeemed. `claimsRemoved` lists every pack on the order. `revoked` lists the packs the buyer no longer owns. |
| 200 | `{ "status": "already-refunded", "orderId": "…", "claimsRemoved": [], "revoked": [] }` | The order was already refunded. Safe to ignore. |
| 404 | `{ "status": "not-found", "orderId": "…" }` | No order with that ID for your key. |

`revoked` can be shorter than `claimsRemoved`. That happens when the buyer also owns a pack through another purchase, which a refund doesn't take away. Add `"test": true` to check a refund without changing anything.

## Errors

Errors have this shape. Nothing is stored when a request fails.

```json
{
  "error": {
    "code": "item_not_permitted",
    "message": "Not permitted for this API key: com.example.pack v2",
    "items": [{ "packId": "com.example.pack", "version": 2 }]
  }
}
```

`items` is included for `unknown_item`, `item_not_permitted`, and `duplicate_item`.

| HTTP | `error.code` | What to do |
| --- | --- | --- |
| 400 | `invalid_request`, `invalid_email`, `duplicate_item`, `unknown_item`, `item_not_permitted` | Fix the request. Sending it again unchanged will fail again. |
| 401 | `unauthorized` | The key is missing, mistyped, or revoked. |
| 403 | `insufficient_scope` | The key can't record orders. Create a new key. |
| 429 | | Too many requests. Wait and try again. |
| 500 | `internal_error` | Try again. Repeating the same order ID is safe. |

## Connecting your payment provider

Most payment providers can call your server when a payment succeeds and when a refund is made, usually with a webhook or a fulfilment URL. Check your provider's documentation for how to set this up, and for how to verify that each request really came from them.

* **Payment succeeded:** call `POST /orders`, using your provider's order ID as `externalOrderId`. Then show or email the voucher code.
* **Refund made:** call `POST /orders/refund` with the same `provider` and `externalOrderId`.
* **Something failed:** a `500`, `429`, or network error is temporary, so try again later. Most providers retry automatically if your server reports a failure. A `400` won't succeed on a retry, so log it and look into it.

## Testing

Add `"test": true` to any request to check it without storing anything. Then try the whole flow once for real: record an order for your own pack with `amount` set to `0`, redeem the code in Elements, and refund the order.

## Vouchers in Elements

Every order you record appears in **Earnings → Vouchers**, with its status. You can also click **New Voucher** there to issue a code by hand, for example for a giveaway or a support case.

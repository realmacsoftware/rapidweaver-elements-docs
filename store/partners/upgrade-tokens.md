---
description: Give owners of an older version a discount on the new version when they buy on your website
---

# Upgrade Tokens

When you release a new version of a pack, you can give owners of the previous version an upgrade discount. If you sell the pack on your own website, an upgrade token tells your website which Elements accounts qualify.

When a buyer clicks **Buy** in the Elements Store, Elements adds a short-lived signed token to your Buy URL. Your server checks the token's signature with the Elements public key and applies the discount. You don't need an API key for this, and Elements doesn't need to know anything about your checkout.

## How it works

1. You set the upgrade discount on the new version of your pack, for example 40% off version 2 for owners of version 1.
2. A buyer who owns version 1 clicks **Buy** on version 2 in the Elements Store.
3. Elements opens your Buy URL with `?upgrade=<token>` added. If the Buy URL already has a query string, it's added with `&upgrade=<token>`.
4. Your server verifies the token and checks that it lists the pack being bought.
5. You apply the discount, for example with a coupon from your payment provider, and the buyer pays the reduced price.
6. You record the order with the [Order API](order-api.md) as usual.

If the buyer doesn't qualify, or Elements can't create a token, Elements opens your plain Buy URL and the buyer pays the full price.

## Set the upgrade discount

The discount belongs to the new version of your pack. In **Dev Packs**, select the new version and set:

* **Upgrades from**: the version that qualifies for the discount, for example 1.
* **Discount**: a whole percentage from 0 to 100, taken off the full price.
* **Keep selling the previous version**: off by default. When it's off, the previous version stops being sold as soon as the new version goes live. People who already own it can still see, download, and update it.

The change takes effect immediately, without review.

## What a token holds

The token is a JSON Web Token (JWT) signed with ES256. Its payload looks like this:

```json
{
  "iss": "https://api.elementsapp.cloud",
  "aud": "realmacsoftware.com",
  "sub": "3c1f0a2e-8d4b-4f7a-9b1e-2a6c5d7e8f90",
  "iat": 1765965000,
  "exp": 1765965900,
  "jti": "u7Kp2xQm9bLe",
  "upgrades": [
    { "packId": "com.example.gallery", "fromVersion": 1, "toVersion": 2, "discountPercent": 40 }
  ]
}
```

| Claim | Meaning |
| --- | --- |
| `iss` | Always `https://api.elementsapp.cloud`. |
| `aud` | Always `realmacsoftware.com`. |
| `sub` | The buyer's Elements account ID. It's an opaque ID, not an email address. |
| `iat` | When the token was issued, in seconds since 1970. |
| `exp` | When the token expires, 15 minutes after `iat`. |
| `jti` | A unique ID for this token. Log it instead of the token itself. |
| `upgrades` | Every pack this account can buy at an upgrade discount right now. |
| `upgrades[].packId` | The pack's Product ID. |
| `upgrades[].fromVersion` | The version the buyer owns. |
| `upgrades[].toVersion` | The version they can buy at a discount. |
| `upgrades[].discountPercent` | The discount you set, from 1 to 100. |

A pack is listed only when the buyer owns `fromVersion`, doesn't already own `toVersion`, and `toVersion` is on sale with a discount above 0. The token can list other developers' packs as well as yours, so always look up your own pack in `upgrades`. It never lists anything else the buyer owns.

## Public keys

Elements publishes its signing keys as a JSON Web Key Set (JWKS). The URL needs no authentication:

```
https://api.elementsapp.cloud/v1/.well-known/jwks.json
```

```json
{
  "keys": [
    { "kty": "EC", "crv": "P-256", "x": "…", "y": "…", "kid": "upgrade-2026-12", "alg": "ES256", "use": "sig" }
  ]
}
```

Each token's header names the key that signed it in `kid`. Elements adds new keys before using them and keeps old keys published until every token they signed has expired. Fetch the key set by URL rather than copying a key into your code, and cache it for a few minutes. JWT libraries such as `jose` do this for you.

## Verify a token

Verify the token on your server. A check in browser JavaScript can be bypassed, so never apply a discount based on one.

1. Check the signature against the key set, and that the algorithm is `ES256`.
2. Check that `iss` is `https://api.elementsapp.cloud`, `aud` is `realmacsoftware.com`, and the token hasn't expired.
3. Find the entry in `upgrades` whose `packId` and `toVersion` match the pack being bought.
4. Apply `discountPercent`.

This Node.js example uses the [`jose`](https://github.com/panva/jose) library (`npm install jose`):

```javascript
import { createRemoteJWKSet, jwtVerify } from 'jose';

const ELEMENTS_KEYS = createRemoteJWKSet(
  new URL('https://api.elementsapp.cloud/v1/.well-known/jwks.json')
);

// Returns the upgrade discount (0-100) for this pack, or 0 if the token doesn't qualify.
export async function upgradeDiscount(token, packId, version) {
  if (!token) return 0;
  try {
    const { payload } = await jwtVerify(token, ELEMENTS_KEYS, {
      issuer: 'https://api.elementsapp.cloud',
      audience: 'realmacsoftware.com',
      algorithms: ['ES256'],
      clockTolerance: 60,
    });
    const pack = payload.upgrades?.find(
      (p) => p.packId === packId && p.toVersion === version
    );
    return pack ? pack.discountPercent : 0;
  } catch {
    return 0; // bad signature, expired, or malformed: charge the full price
  }
}

// For example, on the Buy page for version 2:
// const discount = await upgradeDiscount(req.query.upgrade, 'com.example.gallery', 2);
```

## Things to know

* **Tokens expire after 15 minutes.** If a buyer takes longer, they can click **Buy** in Elements again to get a new one. Check the token when the buyer arrives and keep the result with their checkout session, so a slow checkout still gets the discount.
* **A token can be used more than once while it's valid.** If you want one upgrade per account, store `sub` with the order and check it before you apply the discount again.
* **Pass the discount to your payment provider on your server.** For example, create the checkout session or apply the coupon from your server after verifying the token, rather than putting a coupon code in the page.
* **Record the order with the Order API as usual.** Send the price the buyer actually paid as `amount`.

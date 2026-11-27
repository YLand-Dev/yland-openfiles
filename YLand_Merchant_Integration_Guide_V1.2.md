# YLand Merchant Integration Guide

| Item | Value |
|------|--------|
| Document | YLand Merchant Integration Guide |
| Version | **V1.2** |
| Audience | Merchant server and client developers |
| Status | Matches the current implementation. The web channel was verified in production on 2026-11-09 |
| Date | 2026-11-10 |
| Chinese | [YLand_商户接入指南_V1.2.md](./YLand_商户接入指南_V1.2.md) |
| Replaces | Merchant Integration Guide V1.1 and Merchant SDK Guide V1.1 |

V1.1 used one `yland.js` and one `POST /api/v1/oauth/token` for both launch codes and authorization codes. V1.2 splits web and mobile into independent SDKs.

| | Web | Mobile |
|---|---|---|
| How the user arrives | They click Open in the YLand store | They install the app, then tap Login with YLand |
| What YLand issues | A one-time launch code, `yland_code` | An OAuth authorization code with PKCE |
| Exchange URL | `POST /api/v1/sdk/web/session` | `POST /api/v1/sdk/mobile/session` |
| Browser script | `GET /api/v1/sdk/web/yland-web.js` | `GET /api/v1/sdk/mobile/yland-mobile.js` |
| OAuth redirect | Not used | Required, and it must match the console allow-list exactly |
| Payment notice | The same webhook | The same webhook |

`POST /api/v1/oauth/token` still accepts both grant types for compatibility. New integrations should not use it. A launch code is accepted only by the web session endpoint. An authorization code is accepted only by the mobile session endpoint.

---

## 1. Three questions the merchant must answer

The player registers, browses, and pays on YLand. The merchant's site or app runs on the merchant's own servers.

1. **Who is this?** Use `yland_user_id` (`usr_...`) as the primary key. Do not join accounts by email alone.
2. **What did they buy, and is it still active?** Use the entitlement. The app itself and an in-app item are different SKUs.
3. **What happens after a refund?** Close access when `entitlement.revoked` arrives, and re-check YLand on sensitive paths.

Payment happens on YLand. Access is granted by the merchant, using YLand as the source of truth.

---

## 2. Production hosts

| Use | URL |
|-----|-----|
| Store, Open, and the mobile consent page | `https://www.yland.ai` |
| API | `https://www.yland.ai` |
| Merchant console | `https://console.yland.ai` |
| Open platform | `https://console.yland.ai/merchant/open-platform` |
| Web browser SDK | `https://www.yland.ai/api/v1/sdk/web/yland-web.js` |
| Mobile browser / WebView SDK | `https://www.yland.ai/api/v1/sdk/mobile/yland-mobile.js` |

Every API response uses the same envelope:

```json
{ "ok": true, "data": {} }
```

```json
{ "ok": false, "error": "reason" }
```

The samples below show the object inside `data`.

---

## 3. Console setup

Open **Merchant console → Open platform** and select the app you are integrating.

### 3.1 Credentials

These are generated with the app. Copy the left-hand column. Do not edit it.

| Credential | Use | Where it may live |
|------------|-----|-------------------|
| App ID `app_...` | Identifies the app | May be public |
| Client ID `cli_...` | Session exchange and the browser SDK | May be in the client |
| Client Secret | Server-side session exchange | **Server only** |
| API Key / API Secret | Open API entitlement checks | **Server only** |
| Webhook Secret | Verifies payment notifications | **Server only** |

### 3.2 Webhook

| Field | Web | Mobile |
|-------|-----|--------|
| Webhook URL | The merchant's public `https://...` receiver | The same URL |
| Backup URL | Optional | Optional |
| Events | See the table below | The same set |
| OAuth redirect URIs | **Leave empty** | One per line. Each value must match `redirect_uri` character for character |

A production webhook URL must be **HTTPS**. It must not target localhost, a private network, or a cloud metadata host. `http://localhost` can be saved only outside production, and only when the API allows local HTTP. The receiver must return **2xx**. **Do not redirect.** YLand does not follow 301 or 302. Return within a few seconds. The request times out at 8 seconds.

Subscribe to the events that are actually emitted:

| Event | When | What to do |
|-------|------|------------|
| `order.paid` | A paid order has been fulfilled | Record the order |
| `entitlement.created` | Paid access was granted, or a free claim succeeded | Grant the app or the item identified by `sku_code` |
| `entitlement.revoked` | A full refund completed | Revoke that entitlement immediately |
| `webhook.test` | Someone clicked Send test event | Return 2xx |

The console also lists `entitlement.updated`, `subscription.canceled`, and `subscription.past_due`. Those three are **not emitted** yet. An empty event selection means "deliver every emitted event". `webhook.test` is delivered even when it is not selected.

Click **Send test event**. The delivery log should show success, and the receiver should see:

```json
{
  "event_id": "evt_...",
  "event_type": "webhook.test",
  "created_at": "2026-11-09T15:00:00.000Z",
  "data": {
    "message": "YLand webhook test event",
    "app_id": "app_..."
  }
}
```

### 3.3 App URLs

Set these on the app edit page, not on the webhook form.

- A **web app** needs a Web URL, for example `https://yourapp.com/play`. Open appends the launch code to that URL.
- A **mobile app** needs a package URL. The download does not carry a login code. After install, the app uses section 6.

An app may have both. Open uses the web channel. Download uses the mobile channel.

---

## 4. Webhook (shared by web and mobile)

### 4.1 Request

```http
POST https://yourapp.com/webhooks/yland
Content-Type: application/json
X-YLand-Timestamp: 1734000000
X-YLand-Signature: v1={hex}
X-YLand-Event-Id: evt_...
X-YLand-Event-Type: entitlement.created
```

Signature:

```text
signed_payload = "{X-YLand-Timestamp}.{exact raw body}"
X-YLand-Signature = "v1=" + HMAC_SHA256_HEX(webhook_secret, signed_payload)
```

Sign the **raw body**. Parsing JSON and stringifying it again breaks verification. Reject timestamps more than **300 seconds** away from the current time. Compare signatures in constant time.

### 4.2 Idempotency and retries

The same `event_id` can be delivered more than once. If it was already handled, return 200.

Failed deliveries are retried after 30 seconds, 2 minutes, 10 minutes, 1 hour, and 6 hours, up to **6** attempts. These are **not** retried: HTTP 4xx other than 408 and 429, and any 3xx redirect. HTTP 5xx, timeouts, and network errors are retried. A delivery can also be replayed from the console log.

If no webhook URL is saved, the delivery status is `skipped`. If no webhook secret is saved, the status is `failed`. A merchant endpoint error does **not** move the player's order back to unpaid.

After a webhook secret is rotated, the previous secret remains valid for **24 hours**. Accept either secret during that window.

### 4.3 `order.paid`

Sent after a paid order is fulfilled. Card and crypto payments both include:

| Field | Meaning |
|-------|---------|
| `order_id` | Order id, `ord_...` |
| `app_id` | App |
| `sku_id` | SKU |
| `sku_code` | Merchant SKU code. The default app SKU is `default` |
| `sku_kind` | `app_access` or `iap` |
| `iap_type` | `consumable`, `non_consumable`, or `null` for the app itself |
| `yland_user_id` | The paying user |

Card payments also include `fiat_amount_cents` and `currency`. Crypto payments also include `payment_channel: "crypto"`.

```json
{
  "event_id": "evt_...",
  "event_type": "order.paid",
  "created_at": "2026-11-09T15:23:44.000Z",
  "data": {
    "order_id": "ord_...",
    "app_id": "app_...",
    "sku_id": "sku_...",
    "sku_code": "default",
    "sku_kind": "app_access",
    "iap_type": null,
    "yland_user_id": "usr_...",
    "fiat_amount_cents": 900,
    "currency": "usd"
  }
}
```

### 4.4 `entitlement.created`

```json
{
  "event_id": "evt_...",
  "event_type": "entitlement.created",
  "created_at": "2026-11-09T15:23:44.000Z",
  "data": {
    "entitlement_id": "ent_...",
    "order_id": "ord_...",
    "app_id": "app_...",
    "sku_id": "sku_...",
    "sku_code": "default",
    "sku_kind": "app_access",
    "iap_type": null,
    "yland_user_id": "usr_...",
    "type": "subscription",
    "status": "active",
    "ends_at": "2026-12-09T15:23:44.000Z"
  }
}
```

`type` is the billing type: `buyout`, `subscription`, or `free`. A free claim has `order_id: null` and usually no `ends_at`. For a subscription, `ends_at` is the end of the current period.

Grant from `sku_code`:

- `sku_kind = app_access`: unlock the app.
- `sku_kind = iap` and `iap_type = consumable`: grant the item once for this `order_id`. The same user can buy it again.
- `sku_kind = iap` and `iap_type = non_consumable`: grant the permanent item once. YLand will not sell another copy while an active entitlement exists.

### 4.5 `entitlement.revoked`

Sent when a full refund completes.

```json
{
  "event_id": "evt_...",
  "event_type": "entitlement.revoked",
  "created_at": "2026-11-09T16:00:00.000Z",
  "data": {
    "entitlement_id": "ent_...",
    "order_id": "ord_...",
    "app_id": "app_...",
    "sku_id": "sku_...",
    "yland_user_id": "usr_...",
    "status": "revoked",
    "reason": "refund",
    "refund_id": "rfd_..."
  }
}
```

This event does not currently include `sku_code`. Revoke the local grant by `entitlement_id` or by the `order_id` stored earlier.

### 4.6 Handler

```javascript
import { createHmac, timingSafeEqual } from 'node:crypto'

function verify(secret, timestamp, rawBody, signature) {
  const age = Math.abs(Date.now() / 1000 - Number(timestamp))
  if (!Number.isFinite(age) || age > 300) return false
  const expected = 'v1=' + createHmac('sha256', secret).update(`${timestamp}.${rawBody}`).digest('hex')
  const a = Buffer.from(expected)
  const b = Buffer.from(signature || '')
  return a.length === b.length && timingSafeEqual(a, b)
}

app.post('/webhooks/yland', express.raw({ type: 'application/json' }), async (req, res) => {
  const raw = req.body.toString('utf8')
  const okSig = verify(
    process.env.YLAND_WEBHOOK_SECRET,
    req.header('X-YLand-Timestamp'),
    raw,
    req.header('X-YLand-Signature'),
  )
  if (!okSig) return res.status(401).send('invalid signature')

  const event = JSON.parse(raw)
  if (await alreadyProcessed(event.event_id)) return res.status(200).send('ok')

  if (event.event_type === 'order.paid') await recordOrder(event.data)
  if (event.event_type === 'entitlement.created') await grant(event.data)
  if (event.event_type === 'entitlement.revoked') await revoke(event.data)

  await markProcessed(event.event_id)
  res.status(200).send('ok')
})
```

The reference implementation is `parseWebhook` in `sdk/web/server.mjs`. Mobile uses the same signature. `sdk/mobile/server.mjs` contains the same function.

---

## 5. Web integration

After payment, the store shows Open. The browser opens the merchant Web URL with:

```text
https://yourapp.com/play?yland_code=ONE_TIME_CODE&yland_client_id=cli_...
```

`yland_code` lives for **10 minutes** and can be used **once**. The page must send it to the merchant server. Do not exchange it in the browser with the client secret.

### 5.1 Browser

Load the SDK without `async` or `defer`. Call `takeLaunch()`. It reads the query string or the hash, then removes both parameters from the address bar.

```html
<script src="https://www.yland.ai/api/v1/sdk/web/yland-web.js"></script>
<script>
  var launch = YLandWeb.takeLaunch()
  if (launch) {
    fetch('/session', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(launch)
    }).then(function (res) { return res.json() })
  }
</script>
```

`launch` looks like:

```json
{ "channel": "web", "code": "ONE_TIME_CODE", "clientId": "cli_..." }
```

`takeLaunch()` returns `null` when those parameters are absent. A visitor who opens the merchant site directly uses the merchant's own login. This web channel does not include an OAuth login.

### 5.2 Server exchange

```http
POST https://www.yland.ai/api/v1/sdk/web/session
Content-Type: application/json

{
  "code": "value of yland_code",
  "client_id": "cli_...",
  "client_secret": "server only"
}
```

Success `data`:

```json
{
  "channel": "web",
  "access_token": "atk_...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "openid profile",
  "yland_user_id": "usr_...",
  "app_id": "app_..."
}
```

Load the user's active entitlements for this app:

```http
GET https://www.yland.ai/api/v1/oauth/entitlements
Authorization: Bearer atk_...
```

```json
[
  {
    "id": "ent_...",
    "ylandUserId": "usr_...",
    "appId": "app_...",
    "skuId": "sku_...",
    "skuCode": "default",
    "skuKind": "app_access",
    "iapType": null,
    "orderId": "ord_...",
    "type": "subscription",
    "status": "active",
    "startsAt": "2026-11-09T15:23:44.000Z",
    "endsAt": "2026-12-09T15:23:44.000Z"
  }
]
```

Entitlement fields are camelCase. Webhook `data` fields are snake_case. The list contains only **active** entitlements that have not expired, so one Open can return the app and any items already purchased.

Name and email:

```http
GET https://www.yland.ai/api/v1/oauth/userinfo
Authorization: Bearer atk_...
```

```json
{
  "yland_user_id": "usr_...",
  "name": "Alex",
  "email": "alex@example.com",
  "app_id": "app_...",
  "scope": "openid profile"
}
```

Email is for display. It is not the account key.

### 5.3 Server helpers

`sdk/web/server.mjs` exports:

- `parseWebhook(headers, rawBody, secret)`
- `exchangeLaunchCode(apiBase, { code, clientId, clientSecret })`
- `fetchEntitlements(apiBase, accessToken)`

In production, `apiBase` is `https://www.yland.ai`.

---

## 6. Mobile integration

Mobile does not use `yland_code`. After install, the app starts Login with YLand. The two codes are not interchangeable. Sending a launch code to the mobile session endpoint fails.

The consent page is part of the YLand store web build. Until that build is deployed, `https://www.yland.ai/oauth/authorize` is not available to merchants. The web channel does not need that page.

### 6.1 Client

Load `yland-mobile.js` in the WebView or page. Do not ship the client secret inside the app package.

```html
<script src="https://www.yland.ai/api/v1/sdk/mobile/yland-mobile.js"></script>
<script>
  document.getElementById('login').onclick = function () {
    YLandMobile.startLogin({
      clientId: 'cli_...',
      redirectUri: 'https://yourapp.com/oauth/callback',
      authorizeBase: 'https://www.yland.ai'
    })
  }
</script>
```

`startLogin` creates a PKCE S256 verifier, stores it in `sessionStorage`, and opens:

```text
https://www.yland.ai/oauth/authorize
  ?response_type=code
  &client_id=cli_...
  &redirect_uri=https://yourapp.com/oauth/callback
  &scope=openid%20profile
  &state=...
  &code_challenge=...
  &code_challenge_method=S256
```

A logged-out user signs in on YLand first, then returns to the consent page. Allow redirects to:

```text
https://yourapp.com/oauth/callback?code=AUTH_CODE&state=...
```

Callback page:

```javascript
var back = YLandMobile.takeCallback()
if (back && back.code && back.stateValid) {
  fetch('/session', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      code: back.code,
      redirectUri: back.redirectUri,
      codeVerifier: back.codeVerifier
    })
  })
  YLandMobile.clearCallback()
}
```

`redirect_uri` must already be on the console allow-list, and it must be identical to the value used at authorization time, including scheme, host, port, and path.

### 6.2 Server exchange

```http
POST https://www.yland.ai/api/v1/sdk/mobile/session
Content-Type: application/json

{
  "code": "AUTH_CODE",
  "client_id": "cli_...",
  "client_secret": "server only",
  "redirect_uri": "https://yourapp.com/oauth/callback",
  "code_verifier": "43 to 128 characters"
}
```

On success, `data.channel` is `"mobile"`. The other fields match the web exchange: `access_token`, `expires_in` (3600), `yland_user_id`, and `app_id`. Then call `GET /api/v1/oauth/entitlements`.

The authorization code lives for 10 minutes and can be used once.

`sdk/mobile/server.mjs` exports `exchangeAuthorizationCode(apiBase, { code, clientId, clientSecret, redirectUri, codeVerifier })` and `fetchEntitlements`.

---

## 7. App access and in-app items

| | The app | An in-app item |
|---|---------|----------------|
| Console | App record | In-app products under that app |
| `sku_kind` | `app_access` | `iap` |
| `sku_code` | `default` for the default SKU | The code entered in the console, such as `gems_100` |
| `iap_type` | `null` | `consumable` or `non_consumable` |
| Buying again | Blocked while an active entitlement exists | Only `consumable` can be bought again |

Webhook and entitlement payloads both carry `sku_code` / `skuCode`. Use that value to decide whether to unlock the app or grant one item.

The store detail page currently purchases the app's default SKU (`default`). An in-app product uses the same payment, webhook, and Open entitlement list once the order is created with that `skuId`.

---

## 8. Server-side checks (Open API)

A webhook can be delayed. Before opening a paid feature, check again with the API key. A cache of 1 to 5 minutes is enough. Do not use that cache for refunds or risk checks.

```http
GET https://www.yland.ai/api/v1/open/v1/entitlements/verify?yland_user_id=usr_...&sku_id=sku_...
X-YLand-Api-Key: key_...
X-YLand-Api-Secret: ...
```

```json
{
  "active": true,
  "entitlement": {
    "id": "ent_...",
    "skuId": "sku_...",
    "skuCode": "default",
    "skuKind": "app_access",
    "iapType": null,
    "orderId": "ord_...",
    "type": "subscription",
    "status": "active",
    "endsAt": "2026-12-09T15:23:44.000Z"
  }
}
```

List entitlements for this user and app, including inactive rows:

```http
GET /api/v1/open/v1/entitlements?yland_user_id=usr_...
```

Read an order that belongs to this app:

```http
GET /api/v1/open/v1/orders/ord_...
```

The key can only read its own app.

---

## 9. Suggested local tables

```text
users
  id
  yland_user_id   unique
  created_at

grants
  yland_user_id
  app_id
  sku_id
  sku_code
  sku_kind
  iap_type
  entitlement_id
  order_id
  status          active / revoked
  ends_at
  last_event_id   unique, used to ignore duplicate webhooks
```

---

## 10. Integration order

Web:

1. Save the webhook URL, leave OAuth redirects empty, send a test event, and confirm `webhook.test`.
2. Point the app Web URL at the merchant page.
3. Complete a test purchase. After the platform order is fulfilled, the merchant receives `order.paid` and `entitlement.created`.
4. Click Open. The merchant page receives `ylandUserId` and an entitlement with `skuCode: "default"` and `skuKind: "app_access"`.
5. After a full refund, `entitlement.revoked` arrives and local access closes.

Mobile, after the store consent page is deployed:

1. Add the callback URL to the OAuth allow-list.
2. Call `startLogin` in the app and return to the callback after Allow.
3. `POST /api/v1/sdk/mobile/session` succeeds and returns the same entitlements.

---

## 11. Troubleshooting

| What you see | Cause | What to do |
|--------------|-------|------------|
| The test event never arrives | The URL is not public HTTPS, or the receiver is down | Read `last_error` in the delivery log |
| Signature check fails | The body was re-serialized, or the secret is wrong | Verify the raw body with the current webhook secret |
| The endpoint returns 302 | Redirects are not followed | Return 2xx from the webhook URL itself |
| Open does not add a code | The click downloaded a package instead of opening the Web URL | For a web test, set only the Web URL |
| `yland_code` is rejected | It is older than 10 minutes, or it was already used | Click Open again |
| Session exchange returns 401 | The client secret does not match | Use the value from the console |
| The user is signed in but has no entitlement | The order is not fulfilled yet, or the ids differ | Wait until fulfillment. Do not merge users by email |
| Access survives a refund | `entitlement.revoked` was ignored, or a cache is too long | Handle revoke, and call `verify` before paid actions |
| A launch code was sent to the mobile endpoint | The two codes are separate | Web uses `/sdk/web/session`. Mobile uses `/sdk/mobile/session` |

---

## 12. Go-live checklist

- The webhook URL is public HTTPS, and the test event returns 2xx.
- `order.paid`, `entitlement.created`, and `entitlement.revoked` are handled, with `event_id` deduplication.
- The local user key is `yland_user_id`.
- Web: the landing page sends `yland_code` to the server, and the server calls `/api/v1/sdk/web/session`.
- Mobile: the redirect URI is allow-listed, the server calls `/api/v1/sdk/mobile/session`, and the package does not contain the client secret.
- Client Secret, API Secret, and Webhook Secret exist only in server environment variables.
- Items are granted by `sku_code`. Consumable items are counted per `order_id`.
- Paid features stop working after a refund.

---

## 13. Endpoint index

| Purpose | Method and path |
|---------|-----------------|
| Web browser SDK | `GET /api/v1/sdk/web/yland-web.js` |
| Web session | `POST /api/v1/sdk/web/session` |
| Mobile SDK | `GET /api/v1/sdk/mobile/yland-mobile.js` |
| Mobile session | `POST /api/v1/sdk/mobile/session` |
| Mobile consent page | `GET https://www.yland.ai/oauth/authorize` |
| Current user's entitlements | `GET /api/v1/oauth/entitlements` |
| Current user's profile | `GET /api/v1/oauth/userinfo` |
| Server-side verify | `GET /api/v1/open/v1/entitlements/verify` |
| Server-side list | `GET /api/v1/open/v1/entitlements` |
| Server-side order | `GET /api/v1/open/v1/orders/:id` |

`POST /api/v1/oauth/token` still works. New integrations should use the two session endpoints above.

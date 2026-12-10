# Webhooks: Integration Guide

Webhooks let our platform notify your systems when something happens, for example when a file finishes uploading or a scoring run fails. Instead of polling the API, you register a URL and we send an HTTP `POST` request to it each time a subscribed event occurs.

**On this page**

- [Quick start](#quick-start)
- [Managing webhooks in the dashboard](#managing-webhooks-in-the-dashboard)
- [Events](#events)
- [What we send](#what-we-send)
- [Verifying the signature](#verifying-the-signature)
- [What your server must do](#what-your-server-must-do)
- [Retries](#retries)
- [Testing your webhook](#testing-your-webhook)
- [Quick reference](#quick-reference)
- [FAQ](#faq)

---

## Quick start

1. Create a public HTTPS endpoint on your server that accepts `POST` requests.
2. Add it on the **Webhooks** page of the dashboard and choose the events you want.
3. Copy the **secret** shown for the webhook. You need it to verify requests.
4. Verify the signature on every request, reply with a `2xx` status within 10 seconds, and process the event.
5. Store the `event_id` of each processed event, so a repeated delivery is ignored.

---

## Managing webhooks in the dashboard

You add, edit and delete webhook URLs on the **Webhooks** page of the dashboard. Each URL is one endpoint, and an account can have several, for example one per event type.

![Webhooks item in the dashboard sidebar](../docs/images/webhooks/webhook-sidebar-location.png)

![Create button on the Webhooks page](../docs/images/webhooks/webhook-create-button.png)

![New webhook dialog](../docs/images/webhooks/webhook-create-popup.png)

| Action | Where | What happens |
|---|---|---|
| Add a URL | **Add webhook** button | Creates an endpoint with a target URL, a signing secret and the events it subscribes to. It is active as soon as you save it. |
| Edit a URL | **Edit** on the endpoint | The new values apply to events created after you save. Events created earlier are still sent to the URL they were created with, using the secret they were created with. |
| Delete a URL | **Delete** on the endpoint | The endpoint is removed **permanently** and receives no new events. Events already created for it are still delivered. |

### Fields on the Add / Edit form

| Field | Notes |
|---|---|
| Target URL | Where we send the request. Use an `https://` URL. |
| Name | A name for this webhook. Required. |
| Description | A note about what the webhook is for. Optional. |
| Secret | Used to sign every request. It is shown to you so you can verify signatures. See [Verifying the signature](#verifying-the-signature). |
| Event Subscription | The events this endpoint receives, for example `file.upload.completed`. An endpoint only receives the events it selected. |


### Who can see and manage a webhook

- **Customer and Reseller accounts** in the same tenant share one list. Everyone in that tenant sees the same webhooks and can add, edit and delete any of them. Events for the tenant are delivered to the tenant's webhooks.
- **User accounts** see and manage only their own webhooks.

### Limits

- Each account (or each shared tenant list) can have up to **10** webhook URLs.
- The same URL can't be added twice to the same list. Another account can not use the same URL.

---

## Events

An endpoint only receives the events it subscribed to.

| Upload | Process | Scoring |
|---|---|---|
| `file.upload.started` | `job.processing.started` | `scoring.started` |
| `file.upload.completed` | `job.processing.completed` | `scoring.completed` |
| `file.upload.failed` | `job.processing.failed` | `scoring.failed` |
| ![File upload events](../docs/images/webhooks/file-upload-events.png) | ![File processing events](../docs/images/webhooks/file-process-events.png) | ![Scoring events](../docs/images/webhooks/scoring-events.png) |

Event names follow the pattern `<area>.<action>.<state>`, where the state is `started`, `completed` or `failed`.

---

## What we send

Every delivery is an HTTP `POST` with a JSON body.

### Headers

| Header | Value |
|---|---|
| `Content-Type` | `application/json` |
| `User-Agent` | `Webhook-Dispatcher/1.0` |
| `X-Webhook-Timestamp` | Unix time (seconds) of this delivery attempt |
| `X-Webhook-Signature` | Signature of the request. See [Verifying the signature](#verifying-the-signature) |

### Body

```json
{
  "event": "file.upload.completed",
  "event_id": "6b0xxxxxxxxxxxxxxxxxxxx",
  "timestamp": 1795600000,
  "data": {
    "file_id": "6b0xxxxxxxxxxxxxxxxxxxx",
    "filename": "test_file.pdf",
    "status": "Uploaded",
    "pages": 22,
    "duration_seconds": 4.958189
  }
}
```

| Field | Description |
|---|---|
| `event` | The event name. |
| `event_id` | A unique ID for this event. It stays the **same across retries**, so use it to detect duplicates. |
| `timestamp` | Unix time of this attempt. It is the same value as the `X-Webhook-Timestamp` header. |
| `data` | Details about the event. The fields depend on the event type. |

---

## Verifying the signature

Verify every request so you know it really came from us and wasn't changed on the way.

The signature is an **HMAC-SHA256** of the text `<timestamp>.<raw request body>`, using your webhook's **secret** as the key, written as a hex string. The `X-Webhook-Signature` header carries it in the form `sha256=<hex digest>`.

To verify a request:

1. Read the **raw request body** (the bytes exactly as received) **before** parsing the JSON. Parsing and re-serialising the JSON changes the bytes, and the signature will no longer match.
2. Build the string `<timestamp>.<raw body>` using the value of `X-Webhook-Timestamp`.
3. Compute the HMAC-SHA256 with your secret and compare it with the signature header using a **constant-time** comparison.
4. Reject requests whose timestamp is more than about **5 minutes** old. This protects you against replayed requests.

**Python**

```python
import hashlib
import hmac
import time

def verify_webhook(secret: str, raw_body: bytes, timestamp: str, signature: str) -> bool:
    # Reject old requests (replay protection)
    if abs(time.time() - int(timestamp)) > 300:
        return False

    signed_payload = f"{timestamp}.".encode() + raw_body
    expected = hmac.new(secret.encode(), signed_payload, hashlib.sha256).hexdigest()
    received = signature.removeprefix("sha256=")

    return hmac.compare_digest(expected, received)
```

**Node.js**

```javascript
const crypto = require("crypto");

function verifyWebhook(secret, rawBody, timestamp, signature) {
  // Reject old requests (replay protection)
  if (Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) return false;

  const expected = crypto
    .createHmac("sha256", secret)
    .update(`${timestamp}.`)
    .update(rawBody) // a Buffer, not parsed JSON
    .digest("hex");
  const received = signature.replace(/^sha256=/, "");

  const a = Buffer.from(expected);
  const b = Buffer.from(received);
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
```

In Express, use `express.raw({ type: "application/json" })` on the webhook route so you get the raw body as a `Buffer`.

> Keep your secret out of source control and logs. If it is exposed, change it on the webhook and update your server. See [Changing your secret](#changing-your-secret).

---

## What your server must do

- **Reply with a `2xx` status** to confirm receipt. Any `2xx` counts as delivered.
- **Reply within 10 seconds.** After that the request times out and counts as a failure. Acknowledge first, and do slow work afterwards.
- **Be idempotent.** The same `event_id` can arrive more than once, for example after a retry. Store the IDs you have processed and ignore repeats.
- **Don't depend on order.** Events can arrive out of order, especially after retries.
- **Use HTTPS** and keep your endpoint reachable from the public internet.

---

## Retries

A delivery attempt fails if your server returns a non-`2xx` response, doesn't answer in time, or can't be reached.

| What your server does | Do we retry? |
|---|---|
| `2xx` | No, the event is delivered |
| `5xx` | Yes |
| `408`, `425`, `429` | Yes |
| Any other `4xx` (400, 401, 403, 404, 410 and so on) | **No.** We treat it as a permanent failure |
| Timeout, DNS error, connection refused | Yes |

We make up to **5 retries**, so there are at most **6 attempts** in total. The wait before each retry roughly doubles:

| Retry | Approximate wait |
|---|---|
| 1 | 10 seconds |
| 2 | 20 seconds |
| 3 | 40 seconds |
| 4 | 80 seconds |
| 5 | 160 seconds |

Waits are never longer than about 5 minutes, and a small random variation is added so that many failing events don't retry at the same moment. If your server sends a `Retry-After` header (in seconds), we wait for the longer of the two times, up to 1 hour.

When all attempts are used, the event is marked as failed and is **not retried automatically**. If you missed an event or fetch the data through the API.

### Guarantees

- **At-least-once delivery.** An event can be delivered more than once, but we don't drop it. Always de-duplicate on `event_id`.
- **No ordering guarantee.** Don't rely on events arriving in the order they happened.
- **Retry timing is approximate.** Expect it to be accurate to within about 5 seconds.

---



## Quick reference

| Item | Value |
|---|---|
| Method | `POST`, JSON body |
| Request timeout | 10 seconds |
| Success | Any `2xx` status |
| Maximum attempts | 6 (the first try and 5 retries) |
| Retry waits | About 10, 20, 40, 80 and 160 seconds (maximum about 5 minutes, honours `Retry-After`) |
| Signature | `sha256=` followed by `HMAC_SHA256(secret, "<timestamp>.<raw body>")` as hex |
| Signature headers | `X-Webhook-Signature`, `X-Webhook-Timestamp` |
| De-duplication key | `event_id` |
| Webhook URLs per account | 10 |

---

## FAQ

### Setting up

**Q: Where do I add a webhook URL?**
> On the **Webhooks** page of the dashboard, using the **Add webhook** button. Enter a name and the target URL, choose the events to subscribe to, and save. The webhook is active straight away.

**Q: How many webhook URLs can I add?**
> Up to **10** per account. Customer and Reseller accounts in the same tenant share one list, so their URLs count together.

**Q: Can I add the same URL twice?**
> Same URL can not be used again .

**Q: Which events can I subscribe to?**
> Upload: `file.upload.started`, `file.upload.completed`, `file.upload.failed`.
> Process: `job.processing.started`, `job.processing.completed`, `job.processing.failed`.
> Scoring: `scoring.started`, `scoring.completed`, `scoring.failed`.
> An endpoint only receives the events it selected.

**Q: Can other accounts in my tenant see and change my webhooks?**
> Customer and Reseller accounts in the same tenant share one list and can add, edit and delete any of its URLs. A User account sees only its own.

### Editing and deleting

**Q: What happens when I edit a URL or secret?**
> The change applies to events created after you save. Events created earlier are sent to the URL and signed with the secret they were created with.

**Q: What happens when I delete a webhook?**
> It is removed permanently and receives no new events. Events that were already created for it are still delivered.

### Receiving webhooks

**Q: What should my server return?**
> Any `2xx` status, within 10 seconds. 

**Q: Why did I receive the same event twice?**
> Delivery is at-least-once, so a retry can cause a repeat. Store the `event_id` of every processed event and ignore repeats.

**Q: Do events arrive in order?**
> Not guaranteed, especially after retries. Don't depend on the order.

**Q: How do I check that a request really came from you?**
> Verify the `X-Webhook-Signature` header against an HMAC-SHA256 of `<timestamp>.<raw body>` with your secret. See [Verifying the signature](#verifying-the-signature) for code.

**Q: Why does signature verification fail on my side?**
> The usual causes are parsing the JSON and re-serialising it before computing the signature (use the raw body bytes), using the wrong secret, or comparing with a normal `==` instead of a constant-time comparison.

### Retries and failures

**Q: What happens if my server is down or returns an error?**
> Temporary failures (`5xx`, `408`, `425`, `429`, timeouts and connection errors) are retried with growing waits, up to 6 attempts in total. See [Retries](#retries).

**Q: Why wasn't my event retried?**
> Other `4xx` responses (400, 401, 403, 404, 410 and so on) are treated as permanent and aren't retried. Check that the URL is correct and that your server accepts the request.

**Q: What happens after all retries are used?**
> The event is marked as failed and isn't retried automatically.



### Troubleshooting

**Q: I'm not receiving any events. What should I check?**

1. The event you expect is selected under **Event Subscription**.
2. The URL is correct, public and reachable over HTTPS.
3. Your server returns `2xx` and doesn't block the `Webhook-Dispatcher/1.0` user agent or our requests (check firewalls and bot protection).
4. The event actually happened for the account or tenant that registered the URL.

### Security

**Q: Is it safe to expose my webhook URL?**
> Always verify the signature and reject requests with an old timestamp (older than about 5 minutes). Use HTTPS, and keep the secret out of logs and source control.


# Webhook Functionality: Developer & Integration Guide

Covers the Upload, Routing and Scoring servers and the webhook delivery (API) server.

## Managing webhook URLs in the UI
 
Customers/ Users add, edit and delete webhook URLs from the **Webhooks** page of the dashboard. Each URL is one endpoint, and an account can have several for different events.

![Webhook Sidebar location in frontend](../docs/images/webhooks/webhook-sidebar-location.png)

![Webhook create button on webhook listing page](../docs/images/webhooks/webhook-create-button.png)

![New webhook create popup](../docs/images/webhooks/webhook-create-popup.png)

| Action | Where | What happens |
|---|---|---|
| Add a URL | Webhooks page, **Add webhook** button | Creates an endpoint with a target URL, a signing secret and the events it subscribes to. It is active as soon as it is saved. |
| Edit a URL | Webhooks page, **Edit** on the endpoint | New values apply to events created after the save. Events already queued keep the URL and secret stored on them. |
| Delete | Webhooks page, **Delete** on the endpoint | The endpoint is removed **permanently**. Events already queued are still delivered, because the URL and secret are stored on each event, and their delivery history stays in MongoDB. |

### Fields on the Add / Edit form
 
| Field | Notes |
|---|---|
| Target URL | Must be `https://` in production. This is where the webhook request is sent. |
| Name | A name for the webhook URL. This field is required. |
| Description | A description of the webhook. This field is optional. |
| Secret | Used to sign every request See [Verify the Signature](#5-verifying-the-signature). It is shown to the customer so they can verify signatures. |
| Event Subscription | The events the endpoint subscribes to, for example `file.upload.completed`. An endpoint only receives the events it selected. |
| Active | If turned off, the endpoint is skipped when events fire. |

### Events List

| Upload | Process | Scoring |
|---|---|---|
| `file.upload.started` | `job.processing.started` | `scoring.started` |
| `file.upload.completed` | `job.processing.completed` | `scoring.completed` |
| `file.upload.failed` | `job.processing.failed` | `scoring.failed` |
| ![File Upload events](../docs/images/webhooks/file-upload-events.png) | ![File processing events](../docs/images/webhooks/file-process-events.png) | ![Scoring events](../docs/images/webhooks/scoring-events.png) |

### Who can see and manage a URL
 
Every endpoint belongs to an owner, identified by `ref_id` and `ref_type`:
 
| Role | `ref_id` is |
|---|---|
| Customer | the tenant id |
| Reseller | the tenant id |
| User | the user id |
 
- Accounts that share the same owner (same `ref_id` and `ref_type`), for example two customer accounts in the same tenant, see the same list on the Webhooks page and can add, edit and delete any of those URLs.
- A user account sees only its own URLs.
- Events are matched to endpoints through the same owner. Events for a tenant are delivered to that tenant's shared endpoints.
### How many URLs
 
- Each account can add a maximum of **10** webhook URLs. The limit is counted per owner (`ref_id` and `ref_type`). If two accounts ever share the same `ref_id` and `ref_type`, they share one list, so their URLs are counted together against the same 10.
- Each URL must be unique for its owner. The check uses `ref_id`, `ref_type` and `target_url` together, so the same URL cannot be added twice by the same owner, but a different owner can use it.
- **Delete** removes the endpoint **permanently**.

## 1. Overview
 
The platform notifies external systems about important events (for example a file upload finishing or a scoring job failing) by sending an HTTP `POST` request to a URL the customer registered. This is a webhook.

Key properties:
 
- **Asynchronous:** the servers that produce events never wait for the customer's server.
- **Durable:** every event is stored in MongoDB before delivery is attempted, so nothing is lost on restart.
- **Signed:** each request carries an HMAC-SHA256 signature so receivers can verify it came from us.
- **Retried:** temporary failures are retried automatically with exponential backoff.
- **At-least-once:** an event may be delivered more than once. Receivers must de-duplicate on `event_id`.

## 2. Architecture
 
```mermaid
flowchart LR
  P[Upload / Routing / Scoring server] -->|1. insert event, status=pending| M[(MongoDB)]
  P -->|2. LPUSH event_id| Q[(Redis webhooks:queue)]
  Q -->|3. BLMOVE| W[Delivery server worker]
  W -->|4. load event| M
  W -->|5. signed POST| C[Customer URL]
  W -->|6. delivered / retrying / failed| M
  W -->|retry: ZADD with retry time| D[(Redis webhooks:delayed)]
  D -->|7. promote when due| Q
```

Text version of the same flow:
 
```
Upload / Routing / Scoring server
   1. trigger_webhooks_for_event()  -> find matching endpoints (+ optional override URL)
   2. create_webhook_event()        -> insert event in MongoDB (status = pending)
   3. LPUSH event_id                -> Redis list  webhooks:queue
 
Delivery (API) server
   4. worker_loop()   BLMOVE queue -> processing, load event from MongoDB
   5. send_single_webhook()  -> signed POST to the customer URL
   6. update MongoDB: delivered | retrying | failed
      retrying -> ZADD webhooks:delayed (score = retry time)
   7. promote_due()   moves due items from webhooks:delayed back to webhooks:queue
   8. recover_loop()  re-enqueues events stuck in pending/processing
```

**MongoDB is the source of truth.** Redis is only the "go deliver this" signal. If Redis loses a message, the MongoDB record lets the recovery loop re-queue it.
 
| Component | Responsibility |
|---|---|
| Upload / Routing / Scoring servers (producers) | Create the event document and enqueue its id. They never send HTTP requests to customers. |
| Delivery (API) server | Runs the worker loops, sends requests, records results, schedules retries. |
| MongoDB | `webhook_events` (events and delivery state) and `webhook_endpoints` (customer registrations). |
| Redis | Queue (`webhooks:queue`), in-flight list (`webhooks:processing`), delayed retries (`webhooks:delayed`). |

## 3. Events
 
An event has a **name** (what happened) and an **event_status** (the lifecycle state of the thing it describes). Both are stored in MongoDB. Only the name is sent to the customer.
 
| Field | Meaning | Examples |
|---|---|---|
| `event` | Event name, `<domain>.<action>.<state>` | See the Events list at the top of this guide |
| `event_status` | `started`, `completed` or `failed` | `completed` |
 
The event name is used to match endpoints: an endpoint only receives the events it subscribed to.
 
> **Do not confuse `event_status` with `status`.** `event_status` describes the upload, job or scoring run. `status` describes the *delivery* of the webhook (pending, retrying, delivered, and so on).

## 4. Delivery request format
 
Every delivery is an HTTP `POST` with a JSON body.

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
| `event` | Event name. |
| `event_id` | Unique and **stable across retries**. Use it to de-duplicate. |
| `timestamp` | Unix time of the attempt (same value as the header). |
| `data` | Event-specific payload. The shape depends on the event. |
| `status` | File status. |

## 5. Verifying the signature
 
The signature is an HMAC-SHA256 over the string `<timestamp>.<raw request body>`, keyed with the endpoint's secret, hex encoded. The secret key is fetched from mongodb for that particular webhook endpoint.

Receivers should:
 
1. Read the **raw body bytes** before any JSON parsing. Re-serialising the JSON changes the bytes and breaks the signature.
2. Compute the expected signature from `X-Webhook-Timestamp` and the raw body.
3. Compare with `X-Webhook-Signature` using a **constant-time** comparison.
4. Reject requests whose timestamp is more than about 5 minutes old (replay protection).

## 6. Receiver requirements
 
- Respond with a **2xx** status to acknowledge. Any 2xx counts as delivered.
- Respond **within 10 seconds**. The request times out after that and is treated as a failure. Do heavy work asynchronously after replying.
- **Be idempotent.** The same `event_id` can arrive more than once (retries, or a crash right after a successful send). Store processed ids and ignore repeats.
- Do not rely on ordering. Events may arrive out of order, especially after retries.
- Use HTTPS endpoints in production.

## 7. Retry policy
 
A delivery attempt fails if the receiver returns a non-2xx response, times out, or cannot be reached.
 
| Outcome | Retried? |
|---|---|
| 2xx | No, delivered |
| 5xx | Yes |
| 408, 425, 429 | Yes |
| Other 4xx (400, 401, 403, 404, 410 ...) | **No.** Marked `failed` immediately |
| Timeout, DNS error, connection refused | Yes |
 
**Schedule:** up to `max_retries` retries (default **5**), so at most **6 attempts** in total.

| Retry | Base delay |
|---|---|
| 1 | 10 s |
| 2 | 20 s |
| 3 | 40 s |
| 4 | 80 s |
| 5 | 160 s |
 
Delays double each time, are capped at 300 s, and have a small random jitter added so many failing events do not retry at the same instant. If the receiver sends a `Retry-After` header (in seconds), the longer of the two delays is used, up to 1 hour.
 
When all attempts are used, the event is marked `failed`. It is not retried again automatically.

## 8. Delivery status lifecycle
 
```mermaid
stateDiagram-v2
  [*] --> pending
  pending --> processing
  processing --> delivered: 2xx
  processing --> retrying: retryable failure
  retrying --> processing: retry due
  processing --> failed: non-retryable, or retries used up
  delivered --> [*]
  failed --> [*]
```
 
| Status | Meaning |
|---|---|
| `pending` | Stored, waiting to be picked up by the worker. |
| `processing` | A worker is attempting delivery. |
| `retrying` | Last attempt failed, a retry is scheduled (`next_retry_at`). |
| `delivered` | Receiver returned 2xx. Final. |
| `failed` | Gave up. Final. |

## 9. Endpoints and fan-out
 
Customers register endpoints in the `webhook_endpoints` collection. Each endpoint has a target URL, a secret, the events it subscribes to, and the owner it belongs to (`ref_id` and `ref_type`). For the customer and reseller roles `ref_id` is the tenant id, and for the user role it is the user id.
 
`trigger_webhooks_for_event(ref_id, ref_type, event_name, event_status, payload, override_webhook_url, override_secret)` does the following:
 
1. Looks up active endpoints for that owner and event name.
2. Adds the optional **override URL** (for example a per-request callback URL), unless it is already in the list.
3. Creates one webhook event per target. Each target gets its own event id, status and retry history.
4. Returns the list of created event ids.
Each target is delivered independently. One failing receiver does not affect the others.

## 10. Data model: `webhook_events`
 
| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Event id. Sent to the customer as `event_id`. |
| `webhook_id` | ObjectId or null | Endpoint that produced this event. Null for override URLs. |
| `ref_id`, `ref_type` | ObjectId, string | Owner of the event. `ref_id` is the tenant id for customer and reseller roles, and the user id for the user role. |
| `event` | string | Event name. |
| `event_status` | string | `started`, `completed` or `failed`. |
| `status` | string | Delivery status (section 8). |
| `target_url` | string | Where the request is sent. |
| `secret` | string or null | Signing secret. **Sensitive. Never log it.** |
| `payload` | object | Sent as `data` in the request body. |
| `retry_count` | int | Retries performed so far. |
| `max_retries` | int | Retry limit (default 5). |
| `created_at` | datetime (UTC) | Creation time. |
| `next_retry_at` | datetime or null | When the next retry is due. |
| `delivered_at` | datetime or null | Time of successful delivery. |
| `last_response_code` | int or null | HTTP status of the last attempt. |
| `last_error` | string or null | Short error text, for example `HTTP 500`. |

## 11. Redis keys
 
| Key | Type | Purpose |
|---|---|---|
| `webhooks:queue` | List | Event ids waiting for delivery. |
 
All four servers must use the same Redis instance and the same key names. Enable Redis persistence (AOF) so queued ids survive a Redis restart. The recovery loop covers you if you do not.
 
## 12. Delivery server internals
 
Started from the FastAPI lifespan on the delivery server:
 
- `worker_loop` (run 4 copies for concurrency): blocks on the queue, performs one delivery attempt, writes the result.
- `recover_loop` (run **one** copy): every 60 seconds, re-enqueues events stuck in `pending` or `processing` for more than 2 minutes.
- `promote_due`: called by the worker loop to move due retries from `webhooks:delayed` back to the queue.
Run the delivery server as a **single uvicorn process**. With several processes, the startup step that re-queues `webhooks:processing` can grab messages another process is handling and cause duplicate sends.

## 13. Reliability guarantees
 
- **At-least-once delivery.** Duplicates are possible, and loss is not (barring simultaneous loss of Redis and MongoDB).
- **Duplicate queue entries are harmless.** A worker skips events that are already `delivered` or `failed`.
- **Retry timing is approximate,** accurate to about 5 seconds.
- **No automatic replay of `failed` events.** Re-queue manually if needed (see section 15).

## 14. Security
 
- Always sign with a per-endpoint secret and verify on the receiving side.
- Keep secrets out of logs. Log event ids and status codes only, never the full event document.
- Prefer HTTPS targets. Consider blocking private and internal IP ranges for customer-supplied URLs to prevent server-side request forgery.
- Rotate secrets by updating the endpoint's secret. Events already queued use the secret stored on the event document.

## 15. Operations and troubleshooting
 
| Symptom | Likely cause | What to check |
|---|---|---|
| Events stay `pending` | No worker is running, or the enqueue failed | Delivery server logs, `LLEN webhooks:queue`. The recovery loop re-queues them after about 2 minutes. |
| Events stay `retrying` | Delivery server restarted before the retry was promoted | If the id is missing, re-queue it. |
| Status never changes in MongoDB | Updating with a string id instead of an `ObjectId` | Filters must use `{"_id": ObjectId(event_id)}`. |
| `last_response_code` is 429 | Receiver is rate limiting | Retries back off automatically. Check the receiver's limits. |
| `failed` with 4xx | Wrong or deleted URL, or the receiver rejects the signature | Fix the endpoint, then re-queue. |
| Receiver sees duplicates | Normal at-least-once behaviour | De-duplicate on `event_id`. |
 
**Re-queue a failed event manually:**
 
1. Set `status: "pending"`, `retry_count: 0`, `next_retry_at: null` on the event document.
2. `LPUSH webhooks:queue <event_id>`.
**Useful queries**
 
- Failures in the last day: `{ status: "failed", created_at: { $gte: <24h ago> } }`

## 16. Testing
 
1. Use a fresh [webhook.site](https://webhook.site) URL, or run a local receiver. A single webhook.site URL will start returning 429 after heavy testing.
2. Trigger an event and confirm the document moves `pending -> processing -> delivered` with `last_response_code: 200`.
3. Make the receiver return 500 and confirm: `retrying` with `retry_count` going 1 to 5, then `failed`, with one log line per attempt and no tracebacks.
4. Return 404 and confirm it goes straight to `failed` with `retry_count: 0`.
5. Stop the delivery server while an event is `retrying`, restart it, and confirm the retry still happens.
6. Verify signatures by tampering with one byte of the body in a replayed request and confirming the receiver rejects it.
## 17. Quick reference
 
| Item | Value |
|---|---|
| Method | `POST`, JSON body |
| Request timeout | 10 seconds |
| Success | Any 2xx |
| Max attempts | 6 (1 + 5 retries) |
| Backoff | 10, 20, 40, 80, 160 s (cap 300 s, jittered, honours `Retry-After`) |
| Signature | `sha256=HMAC_SHA256(secret, "<timestamp>.<raw body>")` |
| De-duplication key | `event_id` |

## 18. FAQ
 
### Setting up
 
**Q: Where do I add a webhook URL?**
> On the **Webhooks** page of the dashboard, using the **Add webhook** button. Enter a name, the target URL, choose the events to subscribe to, and save. The endpoint is active straight away.
 
**Q: How many webhook URLs can I add?**
> Up to **10** per account. The limit is counted per owner (`ref_id` and `ref_type`), so accounts that share the same owner share the same 10.
 
**Q: Can I add the same URL twice?**
> Not for the same owner. The URL must be unique for each combination of `ref_id`, `ref_type` and `target_url`. A different owner can use the same URL.
 
**Q: Which events can I subscribe to?**
> Upload: `file.upload.started`, `file.upload.completed`, `file.upload.failed`.
> Process: `job.processing.started`, `job.processing.completed`, `job.processing.failed`.
> Scoring: `scoring.started`, `scoring.completed`, `scoring.failed`.
> An endpoint only receives the events it selected.
 
**Q: Can other accounts in my tenant see and change my webhooks?**
> Accounts with the same owner (same `ref_id` and `ref_type`, for example customer accounts in one tenant) see the same list and can add, edit and delete any of those URLs. A user account sees only its own.
 
### Editing and deleting
 
**Q: What happens when I edit a URL or secret?**
> The change applies to events created after you save. Events that are already queued keep the URL and secret they were created with.
 
**Q: What happens when I delete a webhook?**
> It is removed permanently and receives no new events. Events already queued for it are still delivered, and their delivery history is kept.
 
### Receiving webhooks
 
**Q: What should my server return?**
> Any **2xx** status, within **10 seconds**. Do slow work after replying.
 
**Q: Why did I receive the same event twice?**
> Delivery is at-least-once, so a retry or a crash right after a successful send can cause a repeat. Store the `event_id` of every processed event and ignore repeats.
 
**Q: Do events arrive in order?**
> Not guaranteed, especially after retries. Do not depend on the order.
 
**Q: How do I verify a request really came from us?**
> Check the `X-Webhook-Signature` header against an HMAC-SHA256 of `<timestamp>.<raw body>` using your secret. See section 5 for code.
 
**Q: Why does signature verification fail on my side?**
> The usual causes are parsing the JSON and re-serialising it before computing the signature (use the raw body bytes), using the wrong secret, or comparing with a normal `==` instead of a constant-time comparison.
 
### Retries and failures
 
**Q: What happens if my server is down or returns an error?**
> Temporary failures (5xx, 408, 425, 429, timeouts and connection errors) are retried with growing delays, up to 6 attempts in total. See section 7 for the schedule.
 
**Q: Why was my event marked `failed` after one attempt?**
> Other 4xx responses (400, 401, 403, 404, 410 and so on) are treated as permanent and are not retried. Check that the URL is correct and that your server accepts the request.
 
**Q: What happens after all retries are used?**
> The event is marked `failed` and is not retried automatically. It can be re-queued manually (see section 15).
 
**Q: Can I get a missed event again?**
> Not from the Webhooks page. Ask the platform team to re-queue the event, or fetch the data directly through the API.
 
### Troubleshooting
 
**Q: I am not receiving any events. What should I check?**
1. The endpoint is **Active**.
2. The event you expect is selected under **Event Subscription**.
3. The URL is correct, public, and reachable over HTTPS.
4. Your server returns 2xx and is not blocking the `Webhook-Dispatcher/1.0` user agent or our requests.
5. The event actually happened for the owner who registered the URL.

**Q: An event stays `pending` or `retrying` for a long time. Why?**
> `pending` means no worker has picked it up yet, and the recovery loop re-queues it after about 2 minutes. `retrying` means a retry is scheduled for `next_retry_at`. If either lasts much longer, check that the delivery server is running (section 15).
 
**Q: How can I see the delivery result of an event?**
> Open the event in the `webhook_events` collection and look at `status`, `retry_count`, `last_response_code` and `last_error`.
 
**Q: Why is the status a different field from `event_status`?**
> `event_status` describes the upload, job or scoring run (`started`, `completed`, `failed`). `status` describes the delivery of the webhook. A completed upload can have a failed delivery.
 
### Testing and security
 
**Q: How can I test my endpoint?**
> Use a fresh [webhook.site](https://webhook.site) URL or a small local receiver (section 16). A single webhook.site URL starts returning 429 after heavy testing.
 
**Q: How do I change my secret?**
> Update it on the endpoint. Events already queued still use the secret they were created with, so allow a short overlap and accept both secrets during the switch.
 
**Q: Is it safe to expose my webhook URL?**
> Always verify the signature and reject requests with an old timestamp (older than about 5 minutes). Use HTTPS and keep the secret out of logs and source control.
# Floop Webhook Reference

## Delivery Shape

Floop sends JSON:

```json
{
  "event": "task.proof_submitted",
  "event_id": "uuid",
  "occurred_at": "2026-04-28T17:30:00.000Z",
  "data": {
    "task": {
      "id": "task_id",
      "status": "proof_submitted",
      "title": "Task title",
      "category": "photo_verification",
      "budgetCents": 0,
      "isFree": true
    }
  }
}
```

Task snapshots include task-centric fields such as status, title, description, category, budget, `isFree`, deadline, duration/radius, location address, requester/worker IDs, proof requirements, proof media count, check-in/proof timestamps, payment status, and updated/completed timestamps.

Snapshots omit Stripe IDs, payment setup resume URLs, and raw proof blobs. Call `GET /v1/tasks/:id` for full details and signed media URLs.

## Headers

```text
X-Floop-Signature: sha256=<hex>
X-Floop-Event-Type: <event>
X-Floop-Delivery-Id: <uuid>
```

`X-Floop-Delivery-Id` equals `event_id`.

## Node Verification Example

```ts
import crypto from "node:crypto";

function verifyFloopSignature(rawBody: string, header: string | null, secret: string) {
  if (!header?.startsWith("sha256=")) return false;

  const expected = crypto
    .createHmac("sha256", secret)
    .update(rawBody, "utf8")
    .digest("hex");

  const actual = header.slice("sha256=".length);
  return crypto.timingSafeEqual(
    Buffer.from(actual, "hex"),
    Buffer.from(expected, "hex"),
  );
}
```

Keep the raw body exactly as received. Do not verify a reserialized JSON object.

## Retry Semantics

- Network errors and HTTP 5xx responses are retried by Cloud Tasks with exponential backoff, up to 12 attempts.
- HTTP 4xx responses mark the delivery failed and are not retried.
- HTTP 3xx redirects are not followed.

## Registration Endpoints

| Endpoint | Purpose |
| --- | --- |
| `POST /v1/webhooks` | Create endpoint |
| `GET /v1/webhooks` | List endpoints |
| `PATCH /v1/webhooks/:id` | Update endpoint |
| `DELETE /v1/webhooks/:id` | Delete endpoint |
| `GET /v1/webhooks/:id/deliveries` | List delivery attempts |
| `POST /v1/webhooks/deliveries/:id/retry` | Retry failed delivery |

## Operational Pattern

1. Verify signature.
2. Check idempotency store for `event_id`.
3. Store the event or enqueue background work.
4. Acknowledge with 2xx.
5. Process the task transition.
6. Fetch the task via REST if fresh detail is needed.

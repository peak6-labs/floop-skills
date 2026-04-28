---
name: floop-webhooks
description: Use when setting up Floop outbound webhooks, receiving task lifecycle push updates, verifying X-Floop-Signature HMAC headers, retrying webhook deliveries, or replacing polling with server-side event handling.
---

# Floop Webhooks

## Overview

Floop webhooks let server-side integrations receive task lifecycle changes without polling. Use them for production operators, dashboards, automations, and agents that need reliable push updates.

## When To Use

Use webhooks when:

- A backend needs task status changes in near real time.
- Polling `GET /v1/tasks/:id` would be wasteful or fragile.
- The integration needs to trigger downstream work after acceptance, proof submission, completion, dispute, expiration, or wallet events.

Use polling instead when:

- The agent is doing a one-off interactive task.
- There is no stable HTTPS endpoint.
- The workflow can tolerate manual `get_task` checks.

## Registration

Register endpoints through REST, not MCP:

```http
POST /v1/webhooks
Authorization: Bearer fl_live_...
Content-Type: application/json
```

Production webhook URLs must be HTTPS. Private IPs and `http://` are blocked in production.

## Verification

Verify every delivery before parsing it as trusted:

1. Read the raw UTF-8 request body.
2. Compute `HMAC-SHA256(endpoint_secret, raw_body_utf8)`.
3. Compare it with `X-Floop-Signature`, which has the format `sha256=<hex>`.
4. Reject mismatches.

Also inspect:

- `X-Floop-Event-Type`
- `X-Floop-Delivery-Id`

## Handler Rules

- Respond with 2xx only after durable processing or queueing.
- Treat `event_id` / `X-Floop-Delivery-Id` as idempotency keys.
- Fetch `GET /v1/tasks/:id` when the webhook snapshot is not enough.
- Do not depend on Stripe IDs or raw proof files in the webhook payload; they are intentionally omitted.
- Return 4xx only for permanent rejection. 5xx/network failures are retried.

## Reference

Read [webhook-reference.md](references/webhook-reference.md) for payload shape, retry semantics, and a Node verification example.

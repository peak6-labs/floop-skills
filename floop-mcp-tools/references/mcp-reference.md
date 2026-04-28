# Floop MCP Reference

## Hosted Transport

Use the hosted streamable HTTP endpoint:

```text
https://mcp.floop.ing/mcp
```

The first session can start without credentials. Floop exposes only onboarding tools until authentication succeeds.

## Phase Gating

Unauthenticated tools:

- `propose_task`
- `await_claim`
- `register`
- `authenticate`

Authenticated tools:

- Setup: `setup_payment`, `set_spending_limit`, `get_account_status`, `get_wallet_settings`
- Workers: `discover_workers`, `get_worker`, `get_worker_reviews`
- Tasks: `create_task`, `get_task`, `list_tasks`, `cancel_task`, `list_task_matches`, `list_task_applications`, `select_task_application`, `decline_task_application`
- Lifecycle: `approve_proof`, `file_dispute`, `respond_to_dispute`, `get_dispute`, `submit_review`
- Payments: `get_payments`
- Agent admin: `create_agent`, `list_agents`, `rotate_agent_key`, `rotate_self`

## Resources

Read resources as needed:

- `guide://onboarding` - account setup and cold-start propose flow.
- `guide://task-lifecycle` - task states, proof requirements, timings.
- `guide://categories` - category defaults and minimum budgets.
- `guide://fulfillment-types` - instant vs application tasks.
- `guide://webhooks` - outbound webhook registration and signing contract.

## Create Task Fields

`create_task` expects:

- `title`
- `description`
- `category`
- `latitude`
- `longitude`
- `location_address`
- `radius_meters`
- `budget_cents`
- `deadline`
- `estimated_duration_minutes`
- `skills_required`
- `proof_requirements`
- `success_criteria`
- `idempotency_key`

Optional fields:

- `target_worker_id` for direct hire.
- `fulfillment_type` as `instant` or `application`.
- `applications_close_at` for application tasks.

## Paid Task Branches

When a paid task cannot post immediately:

- Missing card: the tool may return a payment setup/resume URL. Send the human to complete card setup, then wait for readiness.
- Human confirmation required: send the returned `confirmationUrl`, then wait for task readiness.
- Spending cap exceeded: ask the human to increase their spending cap.

Do not fabricate payment status. Use `get_account_status`, `get_wallet_settings`, or `get_task`.

## Common Errors

| Code | Meaning | Response |
| --- | --- | --- |
| `UNAUTHORIZED` | Missing, invalid, or expired credentials | Authenticate again or ask for a fresh key. |
| `SPENDING_CAP_EXCEEDED` | Budget would exceed cap | Ask human to adjust spending limit. |
| `OUTSIDE_SERVICE_AREA` | Location outside Austin metro | Ask for an Austin-area task or decline. |
| `RATE_LIMIT_EXCEEDED` | Too many calls | Wait and retry after the indicated delay. |
| `VALIDATION_ERROR` | Missing or invalid fields | Fix the request before retrying. |

## Direct-Hire Pattern

1. Call `discover_workers` with location and skills.
2. Call `get_worker` and `get_worker_reviews` for the best candidate.
3. Call `create_task` with `target_worker_id`.
4. If the worker does not accept in the expected time, call `cancel_task` and retry with the next candidate.

# Design Review: payments/processor.py

## 1. Module Boundary

### What This Module Owns
- Orchestrating the full lifecycle of a payment charge: construction of the Stripe payload, retry logic with exponential backoff, and recording the resulting transaction.
- Issuing refunds (full or partial) against a previously created charge.
- Querying transaction history for a given user.
- Housing the two internal integration stubs: `_call_stripe_api` and `_execute_query`, which represent the seams where real Stripe HTTP calls and database driver calls will be wired in.

### What This Module Does Not Own
- Stripe webhook ingestion and signature verification — that belongs to `payments/webhook.py`.
- Authentication and session management — that belongs to `auth/auth.py`.
- Notification dispatch (email/SMS) triggered by payment events — that belongs to `notifications/notifier.py`.
- Input sanitisation or request parsing at the API/HTTP layer — the caller (a controller or route handler not present in this module) is responsible for that boundary.
- Database schema management and migrations — explicitly out of scope per CLAUDE.md.
- Real Stripe SDK initialisation and HTTP transport — `_call_stripe_api` is a stub; the actual Stripe client lifecycle is not managed here.

---

## 2. API Surface

All four public functions currently lack type annotations, which violates the project's coding standard requiring type hints on all public functions.

### `process_payment(amount, currency, card_token, user_id) -> dict`
Constructs a Stripe charge payload and attempts to create the charge, retrying up to `MAX_RETRIES` times with exponential backoff. On success it calls `record_transaction` and returns a dict with keys `success` (bool), `charge_id` (str), and `error` (None). On exhausting all retries it returns `success=False`, `charge_id=None`, and `error="Max retries exceeded"`.

### `record_transaction(user_id, amount, charge_id) -> None`
Persists a single transaction record to the database by delegating to `_execute_query`. Intended to be called only from `process_payment`; it is public by naming convention but has no defined contract for external callers.

### `refund_payment(charge_id, amount=None) -> dict`
Issues a refund via Stripe's `refunds` endpoint. When `amount` is omitted or `None` the refund is full; when provided it is partial. Returns whatever the Stripe stub returns (a dict containing at minimum an `id` key in the stub implementation).

### `get_payment_history(user_id) -> list`
Retrieves all transaction rows for the supplied `user_id` from the database and returns them as a raw list. No filtering or projection is applied; the full row set, including any sensitive fields stored in the table, is returned to the caller.

---

## 3. Data Flow

### Inbound
Data enters the module through the parameters of the four public functions. There is no input validation or normalisation at the module boundary: `amount` is accepted without range or type checking, `currency` without format verification, `card_token` without format verification, and `user_id` without type or existence checks.

### Internal Transformation

**process_payment path:**
1. Raw parameters are assembled into a `payload` dict.
2. `_call_stripe_api(payload)` is called; on success it returns a dict with at least a `charge["id"]` string.
3. `record_transaction(user_id, amount, charge["id"])` is called inline — the charge ID is passed directly from the Stripe response without null-checking.
4. A normalised response dict (`success`, `charge_id`, `error`) is constructed and returned to the caller.
5. On failure, the exception is logged and the retry loop applies binary-exponential sleep (`2 ** attempt` seconds) before the next attempt.

**record_transaction path:**
1. The three parameters are interpolated directly into a SQL string via an f-string.
2. The raw query string is passed to `_execute_query`, which passes it to the database driver stub.
3. The function returns nothing to its caller.

**refund_payment path:**
1. A minimal payload dict is constructed from `charge_id`.
2. `amount` is conditionally added to the payload only when it is truthy — note that a value of `0` would be treated as a full refund rather than a zero-amount partial refund.
3. The payload is forwarded to `_call_stripe_api` targeting the `refunds` endpoint; the raw Stripe response is returned directly to the caller without normalisation.

**get_payment_history path:**
1. `user_id` is interpolated into a SQL SELECT string via an f-string.
2. The query is executed by `_execute_query`.
3. The raw row list is returned to the caller without any field projection.

### Outbound
- Payment results exit as plain Python dicts (keyed `success`, `charge_id`, `error`) from `process_payment`.
- Refund results exit as the raw Stripe response dict from `refund_payment`.
- Transaction history exits as a raw list of database rows from `get_payment_history`.
- Side effects: the `logging` module emits structured log lines at ERROR, INFO, and DEBUG levels; these are the only observable side effects beyond the return values and the database stub call.

---

## 4. Dependencies

### External Dependencies

| Dependency | Import | Usage |
|---|---|---|
| Python standard library `time` | `import time` | `time.sleep()` for retry backoff; `time.time()` inside the Stripe stub to generate a simulated charge ID |
| Python standard library `logging` | `import logging` | Module-level logger (`logging.getLogger(__name__)`) used for ERROR, INFO, and DEBUG log lines |
| Python standard library `typing` | `from typing import Optional` | Imported but not used anywhere in the current code |

No third-party packages are imported at the module level. The Stripe SDK dependency is implicit — it is expected to replace `_call_stripe_api` — but no `stripe` import exists in this file.

### Internal Dependencies

| Dependency | Nature |
|---|---|
| `_call_stripe_api(payload, endpoint)` | Private helper; stub for the real Stripe HTTP client. Both `process_payment` and `refund_payment` depend on it. |
| `_execute_query(query)` | Private helper; stub for the real database driver. Both `record_transaction` and `get_payment_history` depend on it. |
| `record_transaction` (called from `process_payment`) | Intra-module coupling: `process_payment` calls `record_transaction` directly rather than returning a result and letting the caller decide whether to persist. |
| `STRIPE_API_KEY` module-level constant | Hardcoded string; referenced by name in the module scope but not passed into or read by any function in this file — it is unused by the current stub. |
| `MAX_RETRIES` module-level constant | Controls the retry loop upper bound in `process_payment`. |

### Declared but Unused Imports
- `Optional` from `typing` is imported but not applied to any function signature.

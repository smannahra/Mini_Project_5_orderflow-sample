# OrderFlow Security Action Plan

## MUST_FIX

| Finding ID | Module | Why Critical |
|---|---|---|
| SEC-001 | payments/processor.py | f-string SQL in `record_transaction` lets an attacker inject arbitrary SQL into the transactions INSERT, enabling data manipulation or exfiltration. |
| SEC-002 | payments/processor.py | f-string SQL in `get_payment_history` allows a crafted `user_id` (e.g. `' OR '1'='1`) to dump the entire transactions table. |
| SEC-003 | payments/processor.py | A live Stripe secret key (`sk_live_…`) is hardcoded in source; any repository exposure grants an attacker full Stripe billing access. |
| SEC-004 | payments/processor.py | `refund_payment` performs no ownership or authorization check, so any caller can refund any charge — direct financial fraud vector. |
| SEC-005 | payments/processor.py | `get_payment_history` accepts an arbitrary `user_id` with no check that the caller owns it, exposing any user's full transaction history. |
| SEC-001 | auth/auth.py | `SECRET_KEY` is hardcoded in source; possession of this value allows offline forgery of any user's session token. |
| SEC-002 | auth/auth.py | Passwords are hashed with unsalted MD5, a broken algorithm crackable in seconds via GPU or rainbow tables. |
| SEC-003 | auth/auth.py | The caller-supplied plaintext password is written to the application log on failed login, handing credentials to anyone with log access. |
| SEC-004 | auth/auth.py | Session tokens are MD5 hashes of deterministic inputs (`user_id + timestamp + SECRET_KEY`); an attacker who knows the key can reproduce any token offline. |

---

## SHOULD_FIX

| Finding ID | Module | Why Important |
|---|---|---|
| SEC-006 | payments/processor.py | `get_payment_history` returns raw database rows including PII fields (e.g. `card_last4`, `email`), broadening the blast radius of any downstream data leak. |
| SEC-007 | payments/processor.py | Full SQL query strings containing `user_id`, `amount`, and `charge_id` are emitted to application logs at INFO/DEBUG level, shipping financial PII to log infrastructure. |
| SEC-005 | auth/auth.py | Session tokens never expire; a stolen token grants permanent access until the server process restarts, giving attackers an indefinite window after any session compromise. |
| SEC-006 | auth/auth.py | `require_auth` confirms only that a token exists — it checks no scope or role claims — so every authenticated user implicitly has access to every protected route. |

---

## NICE_TO_HAVE

| Finding ID | Module | Improvement |
|---|---|---|
| SEC-008 | payments/processor.py | `process_payment` passes `amount` directly to Stripe without range or type validation; adding a guard against zero or negative amounts would prevent unexpected Stripe API behavior and close a minor fraud-enablement path. |

---

## SUMMARY

Both modules share a common root cause: secrets and sensitive values are handled as plain strings with no regard for cryptographic hygiene, confidentiality, or access control. The payments module exposes two independent SQL injection vectors and allows unauthorized reads and refunds across any user's account, making it unsafe to expose to any external caller in its current state. The auth module compounds this by using a broken hashing algorithm, logging plaintext credentials, and issuing deterministically forgeable tokens — meaning an attacker who exfiltrates the repository gains the ability to impersonate any user without any network interaction.

# Missing Test Cases — payments/processor.py

Scope: `payments/processor.py` only.  
Existing coverage: `tests/test_processor.py` (sparse — happy path + one retry test).

---

## process_payment

### Input validation (none exists in the code — tests should document current behaviour and flag it)

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| PP-01 | `amount=0` | Returns `success=False` or raises — zero-value charges should be rejected |
| PP-02 | `amount=-500` | Returns `success=False` or raises — negative amounts must not be forwarded to Stripe |
| PP-03 | `amount=None` | Does not call Stripe; returns a clear error dict |
| PP-04 | `amount="100"` (string) | Does not silently coerce; returns error or raises `TypeError` |
| PP-05 | `currency=None` | Returns error without calling Stripe |
| PP-06 | `currency="INVALID"` (non-ISO code, >3 chars) | Returns error without calling Stripe |
| PP-07 | `card_token=None` | Returns error without calling Stripe |
| PP-08 | `card_token=""` (empty string) | Returns error without calling Stripe |
| PP-09 | `user_id=None` | Returns error or raises before DB write |
| PP-10 | `user_id=""` (empty string) | Returns error before DB write |

### Retry logic

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| PP-11 | All `MAX_RETRIES` (3) attempts raise an exception | Returns `{"success": False, "charge_id": None, "error": "Max retries exceeded"}` |
| PP-12 | Stripe succeeds on the **third** (last) attempt | Returns `success=True`; `_call_stripe_api` called exactly 3 times |
| PP-13 | Stripe fails on attempt 1, succeeds on attempt 2 | `mock_stripe.call_count == 2`; `success=True` (already covered, but assert backoff sleep was called once) |
| PP-14 | Exponential backoff sleep values are correct | `time.sleep` called with `2**0=1` after attempt 1, `2**1=2` after attempt 2 |

### record_transaction integration

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| PP-15 | Successful payment calls `record_transaction` with `(user_id, amount, charge_id)` | `_execute_query` called once with the correct positional args |
| PP-16 | Failed payment (all retries exhausted) does **not** call `record_transaction` | `_execute_query` never called |
| PP-17 | `_call_stripe_api` returns a dict without an `"id"` key | Does not crash with `KeyError`; returns a clear failure response |

### Return value contract

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| PP-18 | Successful payment return dict always contains keys `success`, `charge_id`, `error` | Assert all three keys present |
| PP-19 | Failed payment return dict always contains keys `success`, `charge_id`, `error` | `charge_id` is `None`; `error` is a non-empty string |

---

## record_transaction

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| RT-01 | Called with valid args | `_execute_query` called exactly once |
| RT-02 | `charge_id=None` | Should raise or refuse to write — currently silently inserts `'None'` into the DB |
| RT-03 | `amount=0` | Records the row without error (or validates and rejects) |
| RT-04 | `user_id` contains a single quote (e.g. `"O'Brien"`) | Does not corrupt the SQL string — currently vulnerable; test documents the failure mode |

---

## refund_payment

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| RF-01 | Partial refund: `refund_payment("ch_123", amount=500)` | `_call_stripe_api` payload includes `{"charge": "ch_123", "amount": 500}` |
| RF-02 | Full refund: `amount=None` (default) | Payload does **not** contain `"amount"` key |
| RF-03 | `amount=0` — falsy value | Because `if amount:` is falsy for 0, a zero-amount partial refund silently becomes a full refund; test should document this bug |
| RF-04 | `charge_id=None` | Does not call Stripe; returns error |
| RF-05 | `charge_id=""` (empty string) | Returns error without calling Stripe |
| RF-06 | Stripe raises an exception | Exception propagates uncaught; test documents that caller must handle it |
| RF-07 | Return value contains expected keys from Stripe response | Assert the raw Stripe dict is returned as-is |

---

## get_payment_history

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| GH-01 | Valid `user_id` | `_execute_query` called once; returns whatever the DB stub returns |
| GH-02 | `user_id=None` | Does not build or execute a query; returns error or empty list |
| GH-03 | `user_id` contains a single quote | Query string is corrupted — test documents current SQL-injection behaviour |
| GH-04 | DB returns empty list | Function returns `[]`, not `None` |
| GH-05 | DB returns multiple rows | All rows are returned without filtering |

---

## Notes for test authors

- Patch targets are `payments.processor._call_stripe_api` and `payments.processor._execute_query`.
- Tests marked as "documents current behaviour" are regression tests for known bugs; they should **fail** once the bug is fixed and then be updated.
- `time.sleep` should be patched in all retry tests to keep the suite fast.
- `MAX_RETRIES` is a module-level constant — tests that depend on its value should import it directly so they stay correct if it is changed.

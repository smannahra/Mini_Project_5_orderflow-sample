# Combined Engineering Review — payments/processor.py

Source artifacts: `security_parallel.json` (security agent) · `test_cases.md` (QA agent)  
Reviewed by: Senior Engineering Lead  
Date: 2026-05-09

---

## Security Findings

All 8 findings from the parallel security review, ordered by severity.

| ID | Severity | OWASP Category | Location |
|----|----------|---------------|----------|
| SEC-001 | HIGH | A03:2021 – Injection | `record_transaction`, line 59 |
| SEC-002 | HIGH | A03:2021 – Injection | `get_payment_history`, line 81 |
| SEC-003 | HIGH | A02:2021 – Cryptographic Failures | Module level, line 14 |
| SEC-004 | HIGH | A01:2021 – Broken Access Control | `refund_payment`, lines 64–73 |
| SEC-005 | HIGH | A01:2021 – Broken Access Control | `get_payment_history`, lines 76–83 |
| SEC-006 | MEDIUM | A02:2021 – Cryptographic Failures | `get_payment_history`, line 83 |
| SEC-007 | MEDIUM | A09:2021 – Security Logging and Monitoring Failures | `record_transaction` line 60; `_execute_query` line 96 |
| SEC-008 | MEDIUM | A04:2021 – Insecure Design | `process_payment`, lines 31–37 |

**Summary:** 5 HIGH, 3 MEDIUM. The two most critical classes of risk are SQL injection (SEC-001, SEC-002) and broken access control on financial operations (SEC-004, SEC-005). The hardcoded live Stripe key (SEC-003) is an immediate credential exposure regardless of any other fix.

---

## Missing Test Cases

All 38 missing test cases from the QA review, grouped by function.

### process_payment (19 cases)

#### Input validation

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

#### Retry logic

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| PP-11 | All `MAX_RETRIES` (3) attempts raise an exception | Returns `{"success": False, "charge_id": None, "error": "Max retries exceeded"}` |
| PP-12 | Stripe succeeds on the third (last) attempt | Returns `success=True`; `_call_stripe_api` called exactly 3 times |
| PP-13 | Stripe fails on attempt 1, succeeds on attempt 2 | `mock_stripe.call_count == 2`; assert backoff sleep called once |
| PP-14 | Exponential backoff sleep values are correct | `time.sleep` called with `1` after attempt 1, `2` after attempt 2 |

#### record_transaction integration

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| PP-15 | Successful payment calls `record_transaction` with correct args | `_execute_query` called once with `(user_id, amount, charge_id)` |
| PP-16 | Failed payment (all retries exhausted) does not call `record_transaction` | `_execute_query` never called |
| PP-17 | Stripe response missing `"id"` key | Does not raise `KeyError`; returns a clear failure response |

#### Return value contract

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| PP-18 | Successful payment return dict shape | All three keys (`success`, `charge_id`, `error`) always present |
| PP-19 | Failed payment return dict shape | `charge_id` is `None`; `error` is a non-empty string |

---

### record_transaction (4 cases)

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| RT-01 | Called with valid args | `_execute_query` called exactly once |
| RT-02 | `charge_id=None` | Should raise or refuse to write — currently silently inserts `'None'` into the DB |
| RT-03 | `amount=0` | Records the row without error (or validates and rejects) |
| RT-04 | `user_id` contains a single quote (e.g. `"O'Brien"`) | Does not corrupt the SQL string — test currently documents the failure mode |

---

### refund_payment (7 cases)

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| RF-01 | Partial refund `refund_payment("ch_123", amount=500)` | Payload contains `{"charge": "ch_123", "amount": 500}` |
| RF-02 | Full refund `amount=None` (default) | Payload does **not** contain `"amount"` key |
| RF-03 | `amount=0` — falsy value | Zero partial refund silently becomes full refund due to `if amount:` bug; test documents this |
| RF-04 | `charge_id=None` | Does not call Stripe; returns error |
| RF-05 | `charge_id=""` (empty string) | Returns error without calling Stripe |
| RF-06 | Stripe raises an exception | Exception propagates uncaught; test documents that caller must handle it |
| RF-07 | Return value shape | Raw Stripe dict is returned as-is with expected keys |

---

### get_payment_history (5 cases)

| ID | Test case | Expected behaviour |
|----|-----------|-------------------|
| GH-01 | Valid `user_id` | `_execute_query` called once; rows returned |
| GH-02 | `user_id=None` | Does not execute a query; returns error or empty list |
| GH-03 | `user_id` contains a single quote | Query string is corrupted — test documents current SQL-injection behaviour |
| GH-04 | DB returns empty list | Function returns `[]`, not `None` |
| GH-05 | DB returns multiple rows | All rows returned without filtering |

---

## Overlap Analysis

Cases where a security finding and a missing test case target the **same code path** — fixing the finding without the test (or writing the test without the fix) leaves a gap.

| Security Finding | Test Case(s) | Shared Code / Bug |
|-----------------|--------------|-------------------|
| SEC-001 — SQL injection in `record_transaction` | RT-04 | `user_id` with a single quote corrupts the f-string INSERT query. The test documents the injection vector; the finding mandates parameterised queries as the fix. |
| SEC-002 — SQL injection in `get_payment_history` | GH-03 | `user_id` with a single quote corrupts the f-string SELECT query. Identical root cause to SEC-001 on a different function. |
| SEC-004 — Missing auth check in `refund_payment` | RF-04, RF-05 | No ownership check before issuing a refund. RF-04/RF-05 test null/empty `charge_id` guards; a companion auth test (not yet listed) would assert that an unauthorised `charge_id` is rejected. |
| SEC-005 — Missing auth check in `get_payment_history` | GH-02, GH-05 | Any caller can retrieve any user's history. GH-02 tests `None` user_id; GH-05 tests that all rows are returned unfiltered — the same absence of filtering that makes the access control failure exploitable. |
| SEC-008 — No amount validation in `process_payment` | PP-01, PP-02, PP-03, PP-04 | Zero, negative, `None`, and string amounts are forwarded to Stripe unvalidated. SEC-008 also flags the `if amount:` falsy check in `refund_payment`, which overlaps directly with RF-03. |
| SEC-008 (`if amount:` in `refund_payment`) | RF-03 | `amount=0` is treated as falsy, silently converting a zero partial refund into a full refund. Both the security finding and the test case point at the same one-line bug. |
| SEC-007 — PII written to logs | RT-01, RT-04 | `record_transaction` logs the full SQL string (including `user_id` and `charge_id`) at INFO level. Any test that exercises `record_transaction` with real-looking data will produce log output containing financial PII during the test run unless logging is suppressed. |

**Key takeaway:** 6 of the 8 security findings have at least one directly corresponding missing test. Writing those tests first gives the team a failing red state before implementing fixes, which prevents regressions.

---

## Tradeoffs of Parallel Execution

**Advantages of running the security and QA agents simultaneously:**

- **Speed.** Both reviews completed in the time it would have taken to run one. For a module of this size the wall-clock saving is modest, but the pattern scales: on a large codebase with many modules the cumulative saving is significant.
- **Independent perspective.** Each agent operated without knowledge of the other's output. The overlap section above would not exist if the QA agent had read the security findings first and simply echoed them as test cases — the independent convergence on the same bugs (SEC-008 / RF-03, SEC-001 / RT-04) is stronger evidence that those issues are real and important.
- **Separation of concerns.** The security agent focused on OWASP categories and exploit vectors; the QA agent focused on test coverage and return-value contracts. Neither was distracted by the other's framing, producing cleaner outputs in both directions.

**Disadvantages of running the security and QA agents simultaneously:**

- **Duplicated context cost.** Both agents read the same source file independently. In token-billed or rate-limited environments this doubles the input cost for the shared file. With many files the overhead compounds.
- **No cross-pollination during execution.** A sequential QA agent that had already seen SEC-008 would immediately know to write PP-01/PP-02 and RF-03 as security-motivated tests, not just functional ones. Running in parallel produces correct but shallower test rationale; the overlap must be reconstructed manually (as done above) rather than being woven in from the start.
- **Merge effort.** Parallel outputs require a synthesis step — this document — that sequential execution would not. If the two agents had agreed on shared IDs or a shared schema, merging would be trivial; without that coordination, a human or a third agent must reconcile terminology and avoid duplicate recommendations.
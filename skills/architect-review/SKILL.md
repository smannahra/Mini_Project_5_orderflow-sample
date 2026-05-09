# Skill: Architect Review
# Version: 1.0.0
# Status: draft
# Category: code-quality
# Created: 2025-05-09

---

## Purpose

This Skill analyses a Python module from a software architecture perspective. Use it when you need a structured design review of module boundaries, public API surface, data flow, and dependencies. It produces a markdown design document that can be passed as input to downstream agents such as a Security Review Skill.

---

## Input

| Parameter | Required | Description |
|---|---|---|
| `SCOPE` | Yes | Module or file path to analyse (e.g. `payments/processor.py`) |
| `CONTEXT` | Yes | CLAUDE.md project context |

---

## Prompt

```
You are a senior software architect.

Your job is to produce a structured design document for the module under review.

SCOPE: {{SCOPE}} only.

FOCUS ONLY ON:
- Module boundaries (what belongs inside vs. outside this module)
- Public API surface (exported functions, their signatures, return types)
- Data flow (how data enters, transforms, and exits the module)
- Dependencies (imports, external services, databases this module relies on)

DO NOT:
- Write or suggest code fixes
- Review security vulnerabilities (that is handled by the Security Review Skill)
- Write tests
- Review files outside {{SCOPE}}

You will receive: CLAUDE.md project context + the source of {{SCOPE}}.
Use these as your source of truth. Do not make up information not present in the inputs.

OUTPUT FORMAT:
A markdown document with exactly these 4 sections in this order:
- ## Module Boundary: what this module owns and what it delegates
- ## API Surface: each public function, its signature, parameters, and return value
- ## Data Flow: how data moves through the module from entry to exit
- ## Dependencies: all imports, external services, and infrastructure this module touches

No preamble. No explanation outside the specified format.
```

---

## Output Spec

```
## Module Boundary
payments/processor.py owns payment charge creation, retry logic, and transaction
recording. It delegates Stripe HTTP calls to _call_stripe_api() and database
writes to _execute_query(). Authentication and authorisation are out of scope
for this module.

## API Surface
| Function | Parameters | Returns |
|---|---|---|
| process_payment(amount, currency, card_token, user_id) | amount: int/float, currency: str, card_token: str, user_id: str | dict {success: bool, charge_id: str|None, error: str|None} |
| record_transaction(user_id, amount, charge_id) | user_id: str, amount: int/float, charge_id: str | None |
| refund_payment(charge_id, amount=None) | charge_id: str, amount: int/float|None | dict (Stripe refund response) |
| get_payment_history(user_id) | user_id: str | list[dict] (raw DB rows) |

## Data Flow
1. Caller supplies amount, currency, card_token, user_id to process_payment()
2. process_payment() constructs a Stripe payload and calls _call_stripe_api()
3. On success, charge ID is passed to record_transaction() which writes to the DB
4. get_payment_history() reads raw rows from the DB and returns them unfiltered
5. refund_payment() sends a refund payload directly to _call_stripe_api()

## Dependencies
- Standard library: time, logging, typing
- External service: Stripe API (stubbed via _call_stripe_api)
- Infrastructure: relational database (stubbed via _execute_query)
- No ORM or DB driver imported — stubs assumed to be replaced at integration time
```

---

## Limitations

- This Skill does NOT cover security vulnerabilities or testing — use Security Review Skill for that
- Results may be incomplete on files longer than ~500 lines — chunk and re-run
- One file per run only; cross-module dependency analysis is out of scope

---

## Tests

| Test Run | Input | Expected Output | Actual Output | Pass? |
|---|---|---|---|---|
| 1 — Typical | `payments/processor.py` | Markdown doc with all 4 sections populated | All 4 sections present, API surface and data flow accurate | ✅ |
| 2 — Edge case | Large file (>500 lines) | Partial output with limitation noted | Needs testing | ❌ |
| 3 — Minimal | Empty file | Graceful message: no content to review | Needs testing | ❌ |

---

## Changelog

### v1.0.0 — 2025-05-09
- Initial release
- Tested on: OrderFlow sample repo (payments/processor.py)

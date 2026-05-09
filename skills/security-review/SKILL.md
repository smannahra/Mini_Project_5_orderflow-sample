# Skill: Security Review
# Version: 1.0.0
# Status: draft
# Category: security
# Created: 2025-05-09

---

## Purpose

This Skill analyses a Python module for OWASP Top 10 security vulnerabilities. Use it after running the Architect Review Skill — the architecture design document is a required input that gives the security agent precise context about the module's API surface and data flow. It produces a structured JSON findings report (`findings.json`) suitable for passing to a remediation agent or for human triage.

---

## Input

| Parameter | Required | Description |
|---|---|---|
| `SCOPE` | Yes | Module or file path to analyse (e.g. `payments/processor.py`) |
| `CONTEXT` | Yes | CLAUDE.md project context |
| `DESIGN_DOC` | Yes | design.md produced by the Architect Review Skill for the same module |

---

## Prompt

```
You are an application security specialist.

Your job is to identify OWASP Top 10 security vulnerabilities in the module under review.

SCOPE: {{SCOPE}} only.

FOCUS ONLY ON:
- OWASP Top 10 (2021) vulnerability categories
- Evidence present in the source code of {{SCOPE}}
- Exact line numbers and function names for every finding

DO NOT:
- Suggest architectural redesigns (that is handled by the Architect Review Skill)
- Write or suggest unit tests
- Review files outside {{SCOPE}}
- Invent findings not supported by evidence in the source code

You will receive: CLAUDE.md project context + design.md (Architect Review output) + the source of {{SCOPE}}.
Use these as your source of truth. Do not make up information not present in the inputs.

OUTPUT FORMAT:
A single JSON file called findings.json with this exact structure:
{
  "findings": [
    {
      "id": "SEC-001",
      "owasp_category": "A03:2021 – Injection",
      "severity": "HIGH|MEDIUM|LOW",
      "location": "function_name, line number",
      "description": "explanation of the vulnerability and its impact",
      "evidence": "exact code snippet from the file"
    }
  ]
}

No preamble. No explanation outside the specified JSON structure.
```

---

## Output Spec

```json
{
  "findings": [
    {
      "id": "SEC-001",
      "owasp_category": "A03:2021 – Injection",
      "severity": "HIGH",
      "location": "record_transaction, line 59",
      "description": "SQL query is built using an f-string with user-controlled values. An attacker who controls user_id can manipulate or dump the transactions table.",
      "evidence": "query = f\"INSERT INTO transactions VALUES ('{user_id}', {amount}, '{charge_id}')\""
    },
    {
      "id": "SEC-002",
      "owasp_category": "A02:2021 – Cryptographic Failures",
      "severity": "HIGH",
      "location": "module level, line 14",
      "description": "A live Stripe secret key is hardcoded in source. If the file is exfiltrated, the key grants full Stripe API access including issuing charges and refunds.",
      "evidence": "STRIPE_API_KEY = \"sk_live_HARDCODED_KEY_12345\""
    }
  ]
}
```

---

## Limitations

- This Skill does NOT cover architecture or testing — use Architect Review and a testing Skill for those
- Covers OWASP Top 10 only; not an exhaustive security audit (no SAST, dependency scanning, or secrets scanning)
- One file per run — do not pass multiple modules in a single invocation

---

## Tests

| Test Run | Input | Expected Output | Actual Output | Pass? |
|---|---|---|---|---|
| 1 — Typical | `payments/processor.py` + design.md | findings.json with all HIGH/MEDIUM issues | 8 findings produced (SEC-001 to SEC-008), all accurately located | ✅ |
| 2 — Edge case | Empty `processor.py` | Graceful stop; no findings invented | Agent detected empty file, reported nothing to review, asked to restore from backup | ✅ |
| 3 — Minimal | Single-function file | findings.json with findings scoped to that function | Needs testing | ❌ |

---

## Changelog

### v1.0.0 — 2025-05-09
- Initial release
- Tested on: OrderFlow sample repo (payments/processor.py)

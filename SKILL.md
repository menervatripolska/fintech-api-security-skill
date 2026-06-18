---
name: fintech-api-security
description: Audit fintech APIs using OWASP API Security and financial-domain controls. Use when Codex needs to review authorization, object access, account data exposure, payment APIs, webhooks, idempotency, rate limits, schema validation, audit logs, API gateways, partner APIs, or API test plans for authorized systems.
---

# Fintech API Security

## Purpose

Use this skill to review APIs that expose financial data or perform financial actions. Prioritize broken authorization, data leakage, replay, idempotency, and fraud-enabling design flaws.

## Review Checklist

- Authentication and token validation.
- Object-level authorization for accounts, cards, beneficiaries, transactions, statements, disputes.
- Function-level authorization for admin/support/partner operations.
- Tenant isolation.
- Input validation and schema enforcement.
- Idempotency for payments, refunds, payouts, and transfers.
- Webhook signature verification and replay protection.
- Rate limits and automation controls.
- Error handling without sensitive leakage.
- API versioning and deprecation controls.
- Audit logs with actor, object, action, timestamp, decision, correlation id.

## Payment-Specific API Risks

- Duplicate payment submission.
- Refund amount manipulation.
- Payout destination swap.
- Beneficiary ownership bypass.
- Transaction status race conditions.
- Webhook spoofing or replay.
- Ledger/API reconciliation mismatch.

## Output

Use:

`endpoint/flow | risk | evidence | exploitability | business impact | fix | test | priority`

## Rules

- Only propose testing for authorized systems and safe environments.
- Do not give step-by-step attack instructions against real third-party targets.
- Mark unknown auth behavior as `needs verification`.

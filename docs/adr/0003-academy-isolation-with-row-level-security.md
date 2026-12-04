---
status: accepted
---

# Academy isolation with a shared schema and row-level security

Every table carries an `academy_id`, and Postgres row-level security policies let a signed-in user see only rows of their own Academy. We chose a shared schema over one schema or database per Academy because, at about 20 Academies (D4) and for one developer (D3), a single schema keeps migrations and operations simple, while the database (not each query) still enforces isolation (D1). If an Academy ever needs physical separation, that Academy moves out; the model doesn't change.

## Consequences

- Every new table needs an `academy_id` and a policy before it ships; a table without a policy is a data leak. This needs a check in CI.
- Server code that bypasses row-level security (a service key) is restricted to the outbox dispatcher and administration tasks.

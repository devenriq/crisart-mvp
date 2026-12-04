---
status: accepted
---

# Modular monolith with in-process domain events

Crisart is one deployable app split into domain modules (`docs/architecture/modules.md`), each hexagonal inside. Modules own their tables and talk through domain events delivered in-process via a Postgres outbox table, not through a message broker or separate services. We chose this because one part-time developer on a near-zero budget (driver D3) can't operate several services, while explicit module boundaries keep the door open to extracting one later.

## Consequences

- No module reads another module's tables, even though they share one database. This is enforced by convention and code review, so it needs discipline.
- Listeners (`family`, `alerts`) must be idempotent, because the outbox delivers at least once.

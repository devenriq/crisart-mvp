# Architectural drivers

The facts and constraints that shape Crisart's architecture. Each decision in `docs/adr/` should trace back to one of these. Terms follow `CONTEXT.md`.

| # | Driver | Source | Consequence |
|---|---|---|---|
| D1 | **Multi-academy SaaS from day one.** Many Academies share the platform; each one's data is invisible to the others. | Product owner, 2026-12-04 | Every record belongs to an Academy; isolation is enforced by the platform, not by each query. |
| D2 | **Tolerate short connection drops in class.** The Teacher screens need internet, but scans and Grades made during a drop of a few minutes must not be lost. | Product owner, 2026-12-04 | Teacher actions are queued on the device and retried; every write is idempotent (safe to send twice). No full offline sync engine. |
| D3 | **Solo developer, part-time, near-zero budget** in year one. | Product owner, 2026-12-04 | Prefer managed services on free tiers (database, auth, file storage, hosting) and a single deployable app. Avoid anything that needs a server to babysit. Watch free-tier limits (pausing, storage, backups) and plan the first paid upgrade for when Academies pay. |
| D4 | **Small scale (assumed, not confirmed):** up to ~20 Academies and ~200 Students each in year one. | Assumption, 2026-12-04 | One relational database is plenty; no sharding, queues or caches needed beyond the D2 retry queue. |
| D5 | **Minors' personal data and photos.** Students are mostly children (Peru, Ley 29733). | Domain, 2026-12-04 | Parent consent is recorded at enrollment; Artwork photos are private to the Academy and that Student's Parents; data stays isolated per Academy (D1). Exact legal requirements still need checking. |

## Open drivers (to decide)

- Confirm D4's scale with the first Academies.
- Legal check for D5: consent wording, data retention, and where the data may be stored.
- Product name: is "Crisart" the platform or the first Academy?
- Parent messaging: WhatsApp click-to-chat (pilot) → WhatsApp Business Platform + email (paid).

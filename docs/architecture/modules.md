# Module map

Crisart is a **modular monolith**: one deployable app, split into modules named after the domain (`CONTEXT.md`). Each module is **hexagonal**: domain at the core, ports for what it needs from the outside, adapters for the database, the QR scanner, WhatsApp and email.

Drivers: `drivers.md`. Decisions: `docs/adr/` (0001 shape, 0002 stack, 0003 Academy isolation). A single app fits D3 (solo, near-zero budget); per-Academy isolation (D1) applies to every module.

## Modules

| Module | Owns | Publishes | Listens to |
|---|---|---|---|
| `academy` | Academy, Teachers, configuration: Disciplines, Programs, Skills, Levels, Planned Pace, alert thresholds | `ProgramChanged` | — |
| `students` | Students, Parents, Student Cards, Classes and who is enrolled in them, Monthly Plans, Parent consent | `StudentEnrolled` | — |
| `attendance` | Lessons, Attendance (scan or manual), closing a Lesson | `StudentArrived`, `StudentLeft`, `LessonClosed` | `StudentEnrolled` |
| `assessment` | Grades, Focus Skills, Completed Skills, Feedback (on a Lesson or an Artwork), course progress and Estimated End Date | `GradeGiven`, `SkillCompleted`, `FeedbackGiven` | `LessonClosed`, `ProgramChanged` |
| `portfolio` | Artworks and their photos | `ArtworkFinished` | — |
| `family` | Everything Parents see: Notices, Lesson Summaries, message delivery (WhatsApp, email), Parent notification preferences | — | all of the above |
| `alerts` | Academy alerts: behind Planned Pace, missed Lessons in a row, missing records | — | `StudentArrived`, `LessonClosed`, `GradeGiven` |

## Rules

1. **A module owns its tables.** No module reads or writes another module's tables. It asks through that module's public interface or listens to its events.
2. **Events go in one direction.** `family` and `alerts` only listen; they never call back into the modules that feed them. Adding a new channel (WhatsApp Business, email) touches only `family`.
3. **Events are in-process** (same app, same database transaction where possible). An outbox table guarantees that an event published inside a transaction is delivered once it commits; no external message broker (D3).
4. **Every write is idempotent** (D2): Teacher actions carry a client-generated id, so a retried scan or Grade is recorded once.
5. **Every record belongs to an Academy** (D1). Isolation is enforced by the platform (database policies), not only by each query.
6. **Unvalidated rules are configuration, not code.** Skill lists, Levels, Lessons per Skill and alert thresholds live in `academy` as data per Academy.

## Example flow: a scan reaches the Parent

```
Teacher scans Student Card
  → attendance: record arrival (idempotent)        → publishes StudentArrived
      → alerts: clear "not arrived yet" for that Student
      → family: add a Notice for the Student's Parents
Teacher closes the Lesson
  → attendance: close Lesson                       → publishes LessonClosed
      → family: build one Lesson Summary per Parent → send (pilot: WhatsApp click-to-chat)
      → alerts: flag missing departures, ungraded Students, absences in a row
```

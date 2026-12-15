# DevEvo — Architecture Decisions Log

*Last updated: 2026-12-15*

This document records the key architecture and design decisions made for DevEvo V1, along with the reasoning behind each one and what remains open for future resolution.

---

## 1. Overall Architecture: Modular Monolith

**Decision:** Build V1 as a modular monolith, not microservices.

**Rationale:**
- No production traffic yet, so independent scaling (microservices' main performance advantage) isn't a real need.
- Module boundaries (Identity, Task, Progression, Dashboard) are unproven — cheaper to get wrong inside one codebase than across deployed services.
- The task-completion/XP consistency problem (see §4) is solved for free via a single database transaction, instead of requiring a Saga/outbox pattern.
- Being solo removes the "team ownership boundary" trigger for microservices, but this wasn't the primary driver — the domain model itself isn't settled enough yet to distribute safely.

**Future path:** Keep the option open to extract a module into a real microservice later, as a deliberate, well-scoped learning exercise once module boundaries are proven through real use.

---

## 2. Module Boundaries

Each module owns specific data and exposes a small, deliberate interface to the others. Enforced via Java package visibility (and optionally ArchUnit tests to fail the build on violations).

### Identity Module
- **Owns:** `User` entity, auth/session logic, password hashing.
- **Exposes:** `getUserById()`, `userExists()`, current authenticated user context.
- **API:** `/api/auth/register`, `/api/auth/login`, `/api/auth/logout`

### Task Module
- **Owns:** `Task` (custom + predefined, shared table — see §3), `TaskCompletion`, difficulty logic.
- **Exposes:** `completeTask()`, `getTaskCompletions()`, `wasTaskAlreadyCompleted()`.
- **API:** `/api/tasks`, `/api/challenges`, `/api/tasks/{id}/complete`

### Progression Module
- **Owns:** `XPTransaction` (ledger), `UserProgress`, level formula (see §6).
- **Exposes:** `awardXP()` (idempotent on completion ID), `getCurrentProgress()`, `getXPHistory()`.
- **API:** `/api/progression`, `/api/progression/history`

### Dashboard Module
- **Owns:** nothing — pure read/aggregation layer.
- **Depends on:** Identity, Task, Progression.
- **API:** `/api/dashboard`

**Note:** No module for manual skill registration in V1 — deferred (see §9).

---

## 3. Task vs. Challenge: Shared Table with Type Discriminator

**Decision:** One `Task` table with a `type` column (`CUSTOM` | `PREDEFINED`), not two separate entities.

```sql
Task
├── id
├── type              -- 'CUSTOM' or 'PREDEFINED'
├── owner_id          -- FK to User, NULL for PREDEFINED
├── title
├── description
├── category          -- enum, see §5
├── estimated_effort   -- enum, see §5
├── created_at

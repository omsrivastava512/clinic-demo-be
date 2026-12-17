# Backend implementation readiness assessment

Deliverable #5. What is ready to build, what is blocked on open decisions, and what is explicitly out of MVP scope. This is an assessment, not a build plan: **no schema, migration, or application code exists or is created by this pass.** Every "blocked" item names the decision that unblocks it and the roadmap session that would close it.

Assessed against the live repo state: `clinic-demo-be` main = `ccb5512` (docs, decisions, and model checks only — the repo has zero PRs and holds no operational code), no operational Supabase/Postgres database exists, and `model-checks.cjs` passes 26/26 logical checks (these validate the decision model's internal consistency, **not** PostgreSQL behavior).

---

## Ready (no open decisions needed)

These can proceed at any time and do not depend on S-A…S-E:

| Item | State | Evidence |
|---|---|---|
| Business rule set (commercial layer) | Settled through S37 (5 Nov 2026), byte/hashed in the reconciliation manifest | fee bands, four invoice states, Cash/UPI-only, final whole-balance waiver, immutable lines/payments, package model + upgrade formula, D01 catalog immutability, admin-only MVP — see DECISION_REGISTER Part A |
| Decision model consistency | 26/26 logical model checks pass locally | `model-checks.cjs` (note: logical, not DB-validated) |
| Demo scope | Bounded and scoped: P00–P18, 268 tasks, gates G0–G5, with an explicit boundary table excluding packages, partial/split collections, waivers, refunds from the demo path | `plans/demonstrable-demo/README.md` |
| Documentation foundation for implementation | This folder + Tier-1 sources: every implementation choice traces to a named row (R/A/B) with a settled or open status | DECISION_REGISTER, OPEN_DECISION_BACKLOG |
| Process ground rules | Admin-only MVP, one clinic, integer paise, no SaaS expansion, "confirmed-real-but-rare ⇒ do not pre-build" | mvp-index working tree (R85/R86) |

**What is NOT ready:** anything that touches the database. The repo contains no executable schema, no RPC bodies, no RLS policies, no idempotency mechanism, and no test environment. Everything below is blocked.

## Blocked (an open decision must close first)

Ordered as the roadmap orders the sessions, S-A → S-B → S-C → S-D → S-E. An item may be *designed on paper* earlier, but **none may be implemented or migrated before its session exits**:

| Blocked work | Decisions required | Closes in |
|---|---|---|
| `extra_fees` + `standalone_treatments` DDL (body-region storage) | B-01 (A01), B-02 (A03) | S-A |
| Invoice-line source constraints (typed FKs, mutual exclusivity, once-per-occurrence uniqueness) and schema-wide reference ownership / composite FKs / client-ID rejection | B-03 (A06), B-04 (A02) | S-B |
| Issuance transaction boundary (single RPC vs two — the pivotal call), settlement locking + terminal immutability + admin RLS, balance views + indexes, SQLSTATE error-code scheme, identifier/real-time delivery | B-05 (WIRING-02 Entry 28 / R94), B-06 (A07), B-08 (A09), B-13 (Entry 30), B-14 (Entry 29) | S-C |
| Package entitlement concurrency + upgrade race guards + the MVP-ship call; disposition of owner-call conflicts T043 (retrospective package rates) and T075–T089 (bulk settlement); upgrade review anchor (R92) | B-10 (A11/N51), B-15, B-16, R92 | S-D |
| Idempotency table + claim/replay recovery (key scope depends on S-C's RPC count), attendance-recency fee SQL in Asia/Kolkata, migration strategy (fresh target schema — no legacy to backfill) | B-07 (A08), B-09 (A04), B-11 (A10) | S-E |
| **A live disposable PostgreSQL/Supabase environment** | No operational DB exists; the October audit's "no runnable target SQL, no disposable environment" still holds. The end-to-end atomic-checkout + settlement acceptance tests (the B-11 gate) need one. Owner must provision or approve one. | before any S-E exit can be verified |
| Procedure-selector reconciliation (R84) and A05/A13 defaults | B-12 | S-F (decoupled; blocks the demo's Procedure Logger step P07–P09 only) |

The WIRING-02 sign-off items (B-05, B-13, B-14) are the gating dependency for the entire API/RPC layer: Axis 1's shape of "direct-client writes for single-table entities, RPC for multi-statement clusters" cannot be written until Entry 28's issuance boundary is settled, because the issuance call *is* the largest multi-statement cluster.

## Not blocked, but post-MVP (do not build in the MVP or demo)

Recorded so these are not mistaken for readiness gaps. Each is deferred, not discarded; all carry backlog IDs.

| Item | Where it's recorded | Trigger to revisit |
|---|---|---|
| Reception role + its RLS + package-debt block + no-refund rule | B-17 (S37 §9/§22); admin-only RLS now, reception policies stubbed | After admin-only MVP ships |
| Refund module build (admin-only, mandatory reason; exact refund accounting unreconciled) | B-18 / F06 | Refund policy discussion + ledger design |
| Bulk/concession settlement of many unpaid invoices | B-16 / F16 (T075–T089, owner-call-02) | After demo; operational volume makes it necessary |
| Multi-clinic/branch pricing (sparse overrides) | B-19 (R03) | Second branch decision |
| Retail/inventory, credit wallets, cross-invoice transfer, patient-specific rate engine | B-20 / F25 | Standing rule R86: do not pre-build confirmed-real-but-rare features |
| Generic voids/reversals/reopening | B-21 (R63/R64, DR-01) | Post-MVP review |
| Appointments/reminders, dashboard customization, print/export, offline writes | B-22 (F19–F23) | Post-MVP |
| Legacy vitals/alerts/timeline disposition; paper import | B-23/B-24 (A12, F15) | Data audit before drop/retain |

---

## Readiness verdict (as of 17 Dec 2026)

**The business side of the backend is ready; the implementation side is not.** The rule set is stable, hashed, and free of known business-level contradictions. What is missing is entirely mechanical: the DDL for the two occurrence tables, the line-source constraint set, the issuance transaction shape (the single most consequential open question — B-05), settlement locking/RLS, the idempotency table, package concurrency guards, the recency fee SQL, and a disposable PostgreSQL environment to test any of it. In the roadmap's order, roughly **4.5 hours of owner decision time across five sessions (S-A…S-E)** plus provisioning a test environment converts this from "assessed and blocked" to "implementable." S-F and the post-MVP list are independent of that critical path.

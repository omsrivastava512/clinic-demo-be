# Open decision backlog

Deliverable #2. Every item here needs the owner's decision. **The "Recommended approach" is an AI recommendation, clearly labeled — the owner decides.** Priority is P0 (blocks schema/migrations), P1 (blocks API/RPC or a demo path), P2 (blocks demo completion or is a scoped gap), P3 (post-MVP).

Dependencies use the audit-register sequence: (A01+A03) → (A06+A02) → (A07+A09) → (A04+A11) → (A08+A10).

---

## P0 — blocks schema/migrations

### B-01 · `extra_fees` physical design (A01)
- **Context:** R15/R19/R69 lock that examination/return-gap fees are independent patient-level billing events (first ₹350, 10–29-day gap ₹150, 30+ gap ₹350, never stacked), requiring no `complaint_course_id`, `visit_id`, `visit_services` row, or performed-examination record. The *business* rule is settled; the *table* is not.
- **Dependencies:** A04 (recency SQL reads `extra_fees`), A06 (a fee event is one of the four typed invoice-line sources), R16/R17 bands.
- **Consequence of not deciding:** Invoice-line source constraints (A06) cannot be written; the fee-dedup logic (one fee per physical attendance, patient+date scoping from the mvp-index confirm-answer) has no table to attach to.
- **Alternatives:** (a) dedicated `extra_fees` table with a typed FK into `invoice_line_items`; (b) fee as a column-set on a visit row (rejected by R15 — fee-only checkout needs no visit); (c) a generic billing-event layer (rejected, R19 "combined extra_fees" not universal).
- **Recommended approach (AI):** (a) a small `extra_fees` table: `(id, patient_id, clinic_id, fee_kind CHECK('FIRST_ATTENDANCE','RETURN_GAP'), amount_in_paise BIGINT NOT NULL CHECK >0, occurred_on DATE, recorded_by UUID, created_at TIMESTAMPTZ, received_at ... )`, referenced by `invoice_line_items.extra_fee_id`. Partial unique index `(patient_id, occurred_on, fee_kind)` to enforce one-fee-per-attendance-per-kind. Owner confirms.

### B-02 · `standalone_treatments` DDL + body-region storage (A03)
- **Context:** R26/R27/R28/R29 lock standalone occurrences as independent, patient-linked, unlinked-from-complaint records with mandatory anatomy, `service_id` + catalog-name join, no name snapshot. Q06 is settled; DDL is open.
- **Dependencies:** A02 (ownership), A06 (a standalone occurrence is a line source), R28 body-region requirement.
- **Consequence of not deciding:** The second of the four invoice-line source types has no target; the mandatory-anatomy CHECK cannot be written.
- **Alternatives:** `body_regions` as a Postgres `enum` vs a lookup table. The August `schema_status_map.md` leaned "enum"; the owner's own study module 03 covers lookup-vs-enum tradeoffs.
- **Recommended approach (AI):** a `body_regions` **lookup table** (small, admin-governable, matches the "catalog identity" idiom of D01/R10 and survives adding regions without an enum migration), `standalone_treatments(id, patient_id, clinic_id, service_id NOT NULL REFERENCES services, body_region_id NOT NULL REFERENCES body_regions, performed_at, recorded_by, ...)`. Owner confirms.

### B-03 · Typed invoice-line source FKs + mutual-exclusivity + once-per-occurrence uniqueness (A06)
- **Context:** R34 (working default: typed nullable real source FKs, exactly one logical billable source per line, context FKs don't count) and R35 (uniqueness belongs to the actual occurrence, never `service_id`; one visit to at most one invoice). DDL is open.
- **Dependencies:** A01 (fee source), A02 (ownership), A03 (standalone source), R32/R33 (covered-only zero lines), R62 (package purchase is the fourth source).
- **Consequence of not deciding:** No physical guarantee against double-billing the same occurrence across lines/invoices — the single most important financial integrity control.
- **Alternatives:** (a) four nullable FKs + a `CHECK` that exactly one is non-null + partial unique indexes per source; (b) a single "source" table with a discriminator (rejected — R34 says typed FKs).
- **Recommended approach (AI):** four nullable source FKs (`complaint_visit_id`, `standalone_treatment_id`, `extra_fee_id`, `package_purchase_id`), a `CHECK` that exactly one is set (the provisional form already sketched in `dump/module2_mvp_chat_decision_log §5.2`), and one **partial unique index per source** guaranteeing an occurrence maps to ≤1 line. Owner confirms.

### B-04 · Schema-wide reference ownership / composite FKs / client-ID handling (A02)
- **Context:** R67: multi-entity checkout spans patient/clinic/complaint/visit/invoice. Authenticated backend identity governs; React cannot supply arbitrary IDs. Open: which IDs are stored vs derived, composite FKs (`visit.patient_id == complaint.patient_id == invoice.patient_id`), and how missing/contradictory client IDs are rejected.
- **Dependencies:** everything that writes rows; A07 RLS.
- **Consequence of not deciding:** No consistent tenancy rule; the exact `clinic_id`-trust gap the WIRING-02 proposal names stays open.
- **Recommended approach (AI):** store `patient_id`/`clinic_id`/`complaint_course_id` as real FKs on child rows; add composite FKs or trigger-validated invariants where one write must be self-consistent; derive the submitting staff `clinic_id` from `auth.uid()` server-side (never trust the client's), and reject contradictory IDs with a dedicated error (feeds R96/W02-30). Owner confirms.

---

## P1 — blocks API/RPC, demo reliability, or a demo path

### B-05 · The two-RPC split vs single atomic issuance (WIRING-02 Entry 28 / R94) — **the pivotal one**
- **Context:** R22/R23 lock that a checkout's care + applicable fees + invoice + lines "commit atomically: all or none, no clinical-save-first/bill-later." WIRING-02 Entry 28 proposes **two** back-to-back RPCs — session-commit (clinical: session+visits+visit_services+treatment_events+links) and invoice-commit (invoices+lines) — justified by Entry 8's decoupling of invoice boundary from session boundary (an invoice may consolidate an earlier uninvoiced same-day visit).
- **Dependencies:** B-03, B-04, A07 (locking), A08 (idempotency per RPC), A11 if a package purchase is in the batch.
- **Consequence of choosing wrong:** If the owner wants strict single-transaction issuance, Entry 28 is rejected and the whole Axis-1/Axis-2 recommendation collapses to one RPC; if the owner accepts decoupled clinical/billing commits, R22's "atomic" wording must be re-scoped to "clinical atomic, billing atomic, possibly two commits" and the demo's acceptance scenarios (ACCEPTANCE G3) re-written. **This decision changes the demo's G3 gate and the atomicity acceptance cases.**
- **Alternatives:** (a) keep R22 as written — one RPC, one transaction, invoice always with the care it bills; (b) accept Entry 28 — two RPCs, structural decoupling; (c) hybrid — one RPC by default, the two-commit shape available only when consolidating an earlier uninvoiced visit.
- **Recommended approach (AI):** (c) hybrid, or (a) for the demo and (b) as the forward shape. For the *demo boundary* (one-clinic admin-only, no package records in the demo flow), (a) is the lowest-risk: the demo's five-step flow has no "close session without invoicing" action, so the two commits would fire back-to-back from one click anyway — building the decoupling now buys little for the demo and risks the atomicity acceptance cases. **Owner decides; this gates the demo G3.**

### B-06 · Settlement locking, terminal immutability, RLS (A07)
- **Context:** R41/R46–R50 lock behavior (no over-collection, immutable saved payments, ON DELETE RESTRICT, terminal PAID/WAIVED). Open: `SELECT FOR UPDATE` on invoices during settlement, a trigger enforcing terminal-invoice/payment immutability, and admin-only RLS for this phase (reception RLS post-MVP).
- **Dependencies:** B-05 (which transaction settles), B-09 (balance views).
- **Recommended approach (AI):** row lock on the invoice at settlement start; a BEFORE UPDATE/DELETE trigger rejecting any mutation to a terminal invoice or any saved payment row; admin-only RLS policies now, reception policies stubbed post-MVP. Owner confirms.

### B-07 · Idempotency key/hash/recovery final form (A08)
- **Context:** R60/R61: button-disable + form-preserve are client-side; the backend idempotency key/hash/invoice record is **provisional, not final**. Lost-response recovery is required; a transaction does not identify a repeated request; invoice-number uniqueness does not either.
- **Dependencies:** B-05 (idempotency is per-RPC, so depends on how many RPCs there are), B-06.
- **Recommended approach (AI):** a `billing_operations`/idempotency table: `(operation_kind, clinic_id, client_request_key, canonical_input_hash, actor, result_invoice_id, created_at)`, claimed before side effects, replay returns the saved result before re-evaluating prices (the October audit's design). Owner confirms the key scope (per checkout vs per settlement) and hash inputs.

### B-08 · Safe balance views + indexes (A09)
- **Context:** R54/R57/R66: `billed=SUM(lines)`, `received=SUM(positive payments)`, WAIVED → `forgiven=billed−received`, else `outstanding=billed−received`; no stored header total; collection reports sum dated positive receipts. Open: views/functions that don't multiply line×payment totals through an unsafe join; indexes on `payments(received_at)`, `invoices(clinic_id,status)`.
- **Recommended approach (AI):** two views (or one with CTEs) that aggregate lines and payments separately before joining; the two suggested indexes. Owner confirms the exact view shape.

### B-09 · Attendance-recency fee SQL (A04)
- **Context:** R16/R17: calendar-day gap since the patient's most recent qualifying completed attendance (therapy-only *and* fee-only reset recency), Asia/Kolkata local dates, same-day checkouts recognize earlier visits today, no race on the first-attendance fee.
- **Dependencies:** B-01 (`extra_fees`), B-02/B-03 (what counts as a qualifying attendance), the demo G4 failure cases (concurrent first-attendance).
- **Recommended approach (AI):** a `SECURITY DEFINER` function computing the gap in Asia/Kolkata calendar dates, run inside the issuance transaction, with the B-06 invoice lock preventing two concurrent first-attendance fees. Owner confirms.

### B-10 · Package entitlement concurrency + upgrade race guards + MVP-ship call (A11 / N51 / S34 §6)
- **Context:** R62 locks the business model (10/26, upgrade formula, Day-30, terminal parent, +16, cap copy, one-upgrade finality, payment-independent activation, calculated-zero Mark-as-paid). **Shipping upgrades in MVP is explicitly conditional on bounded engineering effort.** Open: last-unit race on the 10th/26th visit, double-upgrade prevention, server-controlled price/date, schema complexity.
- **Dependencies:** B-05 (is a package purchase in the batch?), B-06/B-07.
- **Recommended approach (AI):** keep ordinary 10/26 offerings + redemption in the demo; **defer the 10→26 upgrade path out of the demo** (it is the bounded-effort, concurrency-heavy piece). Decide the MVP-ship-vs-defer call for the *full* product in roadmap Session S-D. Owner decides.

### B-11 · Migration/backfill vs legacy (A10)
- **Context:** R66/R71/R72: target model (immutable lines, separate payments, 4 states) vs the legacy prototype (older `amount_in_paise`, single `visit_id`, `Pending/Due` ledger). No operational DB exists yet.
- **Recommended approach (AI):** since there is **no operational database**, build the target schema fresh; treat `supabase_migration.md` as historical only; no backfill of real data (there is none to backfill). Write the end-to-end atomic-checkout + settlement test suite against a disposable environment. Owner confirms "fresh, no legacy backfill."

---

## P2 — scoped gaps / demo completion

### B-12 · Procedure-selector ↔ Module 2 reconciliation (R84 / A13)
- **Context:** The 23 Nov procedure record explicitly says its "comparison with Module 2 clinical records and its unresolved register (including complaint-deselection cleanup A13) has not been completed." Open edges named in the record: Reset edge case for a complaint with no active procedures, 10-second window across refresh/navigation, catalog/frequency behavior not specified by the answers, treatment-day rollover convention.
- **Dependencies:** A13 (deselection default: frontend discards), the demo's Procedure Logger step (P07–P09).
- **Recommended approach (AI):** finish the comparison as roadmap Session S-F; default A13 to "frontend discards linked procedures on deselection" (the documented default). Owner confirms the four named edges.

### B-13 · Custom SQLSTATE codes for trigger errors (WIRING-02 Entry 30 / R96)
- **Context:** Every `raise exception` in the migration uses the default `P0001`; the only way to distinguish a cross-chain violation from a missing-access-record from a non-admin owner is message-string matching — the exact fragility `backend-schema-iterations.md` already had to correct twice.
- **Recommended approach (AI):** adopt per-rule-family `errcode`s + one central frontend translator. Owner confirms the code buckets.

### B-14 · Generated-identifier / real-time delivery (WIRING-02 Entry 29 / R95)
- **Context:** session ids, invoice numbers, auto-provisioned `patient_clinic_access` rows return via the write's own response; real-time (if ever) scoped to Daily Ledger, refetch-on-focus first.
- **Recommended approach (AI):** accept as written (consistent with R58). Owner confirms.

### B-15 · Owner-call-02 retrospective package-rate calculation (R89 / T043)
- **Context:** The doctor's T042–T044 example charges 45 days as 30 (long) + 10 (short) + 5 (regular) at package rates, retrospectively. This conflicts with the locked 26-visit entitlement and "no retroactive package reassignment" (R40 / S32 Q40 — committed records immutable).
- **Consequence:** If the owner wants this, it is a new policy that contradicts R40's im mutability; if not, T043 is recorded as an exception the software does not automate.
- **Recommended approach (AI):** treat T043 as an out-of-scope manual exception (the software computes forward package rates; a one-off retroactive re-bill is not an automated feature). Owner confirms.

### B-16 · Bulk/concession settlement of many unpaid invoices (R90 / T075–T089 / F16)
- **Context:** A known/relative patient can accrue many unpaid visit invoices; the doctor wants a single concession settlement ("₹4,000 from a ₹5,000 due"). No bulk-settlement mechanism exists; patient-level settlement was explicitly called "not as sound… loopholes."
- **Consequence:** Without a decision, staff must open each of ~52 invoices and record ₹100 + waiver individually (T080). This is a real operational gap, not an edge case.
- **Recommended approach (AI):** park as **F16 (post-MVP)** — it is explicitly "unreconciled discussion, not approved implementation" on the demonstrable-demo backlog. Revisit after the demo. Owner confirms the deferral.

---

## P3 — post-MVP (recorded so they are not mistaken for MVP gaps)

| ID | Item | Note |
|---|---|---|
| B-17 | Reception role + RLS + package-debt block + no-refund | S37 §9/§22; first planned post-MVP addition. RLS stubbed in B-06. |
| B-18 | Refund module build (admin-only, mandatory reason) | Business behavior settled (S31 Q22, S33 T73); exact refund accounting **not yet reconciled** — see F06. |
| B-19 | Multi-clinic/branch pricing (R03) | Deferred; sparse overrides preferred, not contracted. |
| B-20 | Retail/inventory, credit wallets, cross-invoice transfer, patient-specific rate engine | Excluded (F25). Standing rule R86: do not pre-build. |
| B-21 | Generic voids/reversals/reopening (R63/R64, DR-01) | Deferred post-MVP review. |
| B-22 | Appointments/reminders, dashboard customization, print/export, offline writes | Future (F19–F23). |
| B-23 | Legacy vitals/alerts/timeline disposition (A12/N09–N11) | Audit dependency/data before drop/retain. |
| B-24 | Historical paper transcription/import (F15) | Separate module; no launch-day imports. |

---

## What is *not* on this backlog (settled — do not re-decide)
The commercial layer is settled through S37: fee bands, four invoice states, Cash/UPI-only, final whole-balance waiver, immutable lines/payments, package model + upgrade formula, D01 catalog immutability, admin-only MVP. These appear in the register as **Settled**; they are *not* open. The open set is entirely the **implementation** (B-01–B-11) plus **three owner-call/policy conflicts** (B-15, B-16) and **two sign-off integration rows** (B-05, B-13–B-14).

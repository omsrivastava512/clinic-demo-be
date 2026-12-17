# Decision-resolution roadmap

Deliverable #4. Six dependency-ordered discussion sessions that close the open backlog. **Sessions are proposals for the owner; no session makes a consequential decision on the owner's behalf.** Each session names the open items it would close, the inputs to read, and the exact decision questions. The order reuses the audit register's recommended sequence (A01+A03 → A06+A02 → A07+A09 → A04+A11 → A08+A10), re-sequenced to fold in the WIRING-02 sign-off and the owner-call conflicts where they actually land.

Prerequisite for all sessions: the owner has read `DECISION_REGISTER.md` (what is settled) and `OPEN_DECISION_BACKLOG.md` (what is open), so each session starts from "this is decided, this is not."

---

## Session S-A · Core occurrence DDL — **closes B-01, B-02**
**~45 min. First session; nothing else depends on it being right.**
- **Open items:** `extra_fees` physical design (A01); `standalone_treatments` DDL + body-region storage (A03).
- **Read:** `examination-fees.md`, `clinical-records.md` (R26–R29), backlog B-01/B-02, `dump/module2_mvp_chat_decision_log §5.2` (the provisional CHECK form).
- **Decide:**
  1. `extra_fees` table shape + the partial-unique "one fee per attendance per kind" index (B-01).
  2. `body_regions` as lookup table vs enum, and the `standalone_treatments` columns (B-02).
  3. Confirm fee bands are *data* (config rows) vs *code* (the ₹350/₹150 values are settled; where they live is open).
- **Exits when:** both DDLs are written to a spec (not SQL) and the owner signs. This unblocks S-B.

## Session S-B · Line-model + ownership — **closes B-03, B-04**
**~45 min. Depends on S-A (the four source types now exist).**
- **Open items:** typed source FKs + mutual-exclusivity CHECK + once-per-occurrence uniqueness (A06); schema-wide reference ownership / composite FKs / client-ID handling (A02).
- **Read:** `checkout-and-invoice-lines.md` (R34/R35), backlog B-03/B-04.
- **Decide:**
  1. The four nullable source FKs + exactly-one CHECK + one partial-unique index per source (B-03).
  2. Which IDs are stored vs derived; composite FK invariants; how contradictory client IDs are rejected (B-04) — this also fixes the `clinic_id`-trust gap WIRING-02 names.
- **Exits when:** the invoice-line constraint set is specified. Unblocks S-C.

## Session S-C · Settlement integrity + the pivotal two-RPC call — **closes B-05, B-06, B-08, B-13, B-14**
**~60 min. The most consequential session: Entry 28 (R94) is decided here, and it reshapes the demo's G3 gate.**
- **Open items:** the two-RPC vs single-issuance split (WIRING-02 Entry 28 / B-05); settlement locking + terminal immutability + admin RLS (A07 / B-06); safe balance views + indexes (A09 / B-08); SQLSTATE error codes (Entry 30 / B-13); identifier/real-time delivery (Entry 29 / B-14).
- **Read:** `payments-and-settlement.md`, `plans/frontend-backend-wiriing-proposal.md` (Axes 1–4), backlog B-05/B-06/B-08/B-13/B-14, the demo `ACCEPTANCE.md` G3 cases.
- **Decide, in order:**
  1. **The pivotal call (B-05):** single atomic issuance (R22 as written) vs two back-to-back RPCs (Entry 28) vs hybrid (one for the demo, two forward). **This decision rewrites the demo G3 acceptance cases and the idempotency scope in B-07.**
  2. Row-lock + terminal-immutability trigger + admin-only RLS (B-06).
  3. Balance view shape + the two indexes (B-08).
  4. Accept or decline Entry 30 (custom errcodes) and Entry 29 (response/real-time) — both lower-stakes (B-13, B-14).
- **Exits when:** the issuance transaction boundary is fixed and the demo G3 is re-scoped to match. Unblocks S-D.

## Session S-D · Packages + owner-call conflicts — **closes B-10, B-15, B-16, R92**
**~45 min. Depends on S-C (is a package purchase in the settlement batch?).**
- **Open items:** package entitlement concurrency + upgrade race + the MVP-ship call (A11/N51 / B-10); owner-call-02 T043 retrospective package-rate calc (B-15); bulk/concession settlement T075–T089 (B-16); upgrade review calendar-vs-30-day anchor (R92).
- **Read:** `packages.md`, `upcoming/clinic-owner-call-02…transcript` T028–T032/T042–T044/T075–T089, backlog B-10/B-15/B-16.
- **Decide:**
  1. **MVP scope:** ordinary 10/26 redemption in the demo; **10→26 upgrade path deferred out of the demo** (bounded-effort piece) — confirm (B-10).
  2. Last-unit race guard + double-upgrade prevention spec (B-10), server-controlled price/date.
  3. **T043:** confirm retrospective package-rate re-billing is a **manual out-of-scope exception**, not an automated feature (B-15) — it otherwise contradicts R40 immutability.
  4. **T075–T089:** confirm bulk/concession settlement is **deferred (F16, post-MVP)** (B-16).
  5. Close R92 (review anchor = 30 consecutive days from start date, not calendar month-end) if the owner agrees.
- **Exits when:** package concurrency is specced and both owner-call conflicts are dispositioned. Unblocks S-E.

## Session S-E · Recovery + migration + remaining integration — **closes B-07, B-09, B-11**
**~45 min. Depends on S-C (how many RPCs idempotency protects) and S-A (recency reads `extra_fees`).**
- **Open items:** idempotency key/hash/recovery final form (A08 / B-07); attendance-recency fee SQL (A04 / B-09); migration/backfill vs legacy (A10 / B-11).
- **Read:** `idempotency_retry_audit.md` (the mechanism audit + `billing_operations` design), `audit-2026-10-24/architecture-decisions.md` (lock-ordering contract, `lpad` defect), backlog B-07/B-09/B-11.
- **Decide:**
  1. Idempotency table `(operation_kind, clinic_id, client_request_key, canonical_input_hash, actor, result_invoice_id)`; key scope per S-C's RPC count; "claim before side effects, replay returns saved result" (B-07).
  2. Recency function in Asia/Kolkata, inside the issuance transaction, under the S-C invoice lock (B-09).
  3. **Fresh target schema, no legacy backfill** (there is no operational DB); the end-to-end atomic-checkout test suite is the acceptance gate (B-11).
- **Exits when:** the recovery + recency + migration strategy is fixed. Unblocks S-F.

## Session S-F · Scope + parked edges — **closes B-12, R84, A05/A13 defaults**
**~30 min. Independent of the money-path sessions; can run any time after S-A.**
- **Open items:** procedure-selector ↔ Module 2 reconciliation (R84 / B-12); the four named procedure-record edges (no-active-procedures Reset count, 10s window across refresh, catalog/frequency unspecified, treatment-day rollover); A05 complaint-inactivity default; A13 deselection default.
- **Read:** `decisions/frontend-workflows/procedure-selector.md`, `UNRESOLVED_AND_AUDIT_REGISTER` Category C, backlog B-12.
- **Decide:**
  1. Default A13 to "frontend discards linked procedures on deselection" (the documented default) — confirm (B-12).
  2. Default A05 to "complaints stay active indefinitely, no auto-close" — confirm.
  3. Resolve the four procedure-record edges; record the treatment-day rollover convention.
- **Exits when:** the frontend workflow record can drop its "comparison with Module 2 unfinished" caveat.

---

## Suggested order and why
`S-A → S-B → S-C → S-D → S-E → S-F.` S-C is the keystone (the two-RPC decision reshapes the demo and idempotency), so it sits after the DDL sessions that define what gets committed and before the packages/recovery sessions that build on the transaction shape. S-F is decoupled and can slip in whenever. **Total: ~4.5 hours of owner time across six sessions.** No session makes a consequential decision alone; each produces a *proposed* disposition the owner signs.

**What is already settled and does NOT need a session:** the entire commercial layer (fee bands, four states, Cash/UPI, final whole-balance waiver, immutable lines/payments, package model + upgrade formula, D01 catalog immutability, admin-only MVP). Those are in the register as Settled. The sessions settle only the **implementation** (S-A–S-E) and **two policy conflicts + one scoped gap** (S-D, S-F).

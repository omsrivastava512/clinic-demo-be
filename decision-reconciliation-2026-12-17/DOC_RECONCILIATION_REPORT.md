# Documentation reconciliation report

Deliverable #3. Concrete contradictions, obsolete material, and gaps found across the source set. Each entry names the two (or more) sources in conflict and gives a **recommended disposition** (which wins / is retired / is pending owner call). Recommended dispositions are AI recommendations; the owner decides. The rule throughout is the owner's own: **subject-specific explicit approvals win, not a blanket newest-file-wins rule; a later assistant proposal is not approval** (reconciliation-2026-10-27 §precedence).

## §1 · `plans/mvp/mvp-index.md` — working tree vs committed `main`
- **Conflict:** The committed `main` copy lists six open "confirm-questions." The working-tree copy has all six answered directly by the owner and adds the standing "confirmed-real-but-rare" meta-rule.
- **Dispositions:** Working-tree version is authoritative for those six answers (R85/R86 in the register). The committed copy is **stale** for confirm-answers 1–6.
- **Recommendation (AI):** commit the working-tree `mvp-index.md` (it already carries the owner's answers). No policy conflict — purely a stale-committed-file issue.

## §2 · `schema_status_map.md` (30 Aug 2026) vs the six topic pages
The August map was built from Module 2 logs *before* the S23 fee-semantics and S25–S37 package-model lock-ins. Three of its DECIDED items are now obsolete or contradictory:
1. **`patient_rate_overrides` component table** (override_type/amount/reason/granted_by/expires_at/is_active) → superseded by **per-patient rate fields on `patients`** (mvp-index "structural revision": the exceptions-only table would silently overcharge existing patients after a price rise). **Obsolete.**
2. **`visits`/`packages` three-state `override_status` CHECK ('none','pending','approved') + `computed_refund`/`final_refund`/`override_reason`/`override_by` columns** → the MVP has no request-and-approve override workflow; waivers are a single final whole-balance settlement (R51–R56), and packages carry no payment/refund status (S32 Q39, R62). **Obsolete for MVP; retained only as a post-MVP refund-module shape (F06/B-18).**
3. **`package_day_waivers`, `clinic_closures`, `clinics.recurring_closed_weekdays`, `packages.package_mode CALENDAR/VISIT_BASED` + `visits_promised`/`duration_days`** → superseded by the S27–S30 package model (26 hard cap, 1/day, Sunday-skip counting, fixed 30-day review anchored to start date, `package_catalog` + `packages` naming). The August "package mode" split is not in the settled model. **Obsolete.**
4. **`clinics.consultation_fee_first/subsequent_in_paise` "confirmed obsolete"** — the map itself marks them obsolete, and S23 replaced the tier-rate consultation model with independent `extra_fees` bands (₹350/₹150/₹350 by gap, not by clinic tier rate). **Confirmed obsolete.**
- **Still-valid from the August map:** the fee-dedup trigger scoping to `patient_id + date` (confirmed by mvp-index confirm-answer 3), the `v1_allow_all` → real-RLS urgency (A07), and "money stays integer paise, total = sum of parts." These agree with the topic pages and are not conflicts.
- **Recommendation (AI):** mark `schema_status_map.md` as **historical (pre-S23)** in its header; do not delete. The four superseded table designs move to B-18/B-19 (post-MVP) so they are not mistaken for MVP DDL.

## §3 · `docs/schema/supabase_migration.md` (23 Jul) — sampled defects (not an exhaustive audit)
Per owner directive, this is sampled for specific defects only, all superseded by Tier-1:
- **Stored header `total_amount`** on invoices → contradicted by R31/R54 (billed = SUM of immutable lines; no authoritative header total). **Obsolete.**
- **Single nullable `invoices.visit_id`** (one visit per invoice) → contradicted by R25/R35 (an invoice carries distinct lines across complaints/standalone/fee; one visit ≤ one invoice, not one invoice ≤ one visit). **Obsolete.**
- **Default `Paid` on new invoices** → contradicted by R37/R75/R81 (default is UNPAID; PAID/WAIVED are terminal closures). **Obsolete.**
- **Permissive `USING (true)` RLS policies** (≈lines 1054–1068) → contradicted by A07 (real admin-only RLS; `v1_allow_all` is the named urgent fix). **Obsolete.**
- **`lpad(counter,4)` invoice-number counter** → the October audit's `lpad(counter::text,4)` defect: counter ≥ 10000 truncates to 4 chars ("1000"). **Defect, not policy.**
- **`daily_ledger` hardcoded `'Complete'` status** → contradicted by R37's four states; WIRING-02 Axis 3 flags the Waiting/In-Therapy/Paid badge idea as unbacked. **Obsolete constant.**
- **`v1_allow_all` on every table** → the single most-urgent item (A07).
- **Recommendation (AI):** the migration is a **historical draft, not to be migrated**. Add a one-line header note (in a PR, not by rewriting the SQL) pointing to the six topic pages as authority. Do not fix its SQL in this pass.

## §4 · `handover-index.md` standing note vs `specialty-decision-log.md` Entry 2 (fee-dedup scoping)
- **Conflict:** WIRING-02 §1 surfaces that `handover-index.md`'s Standing Cross-Cutting Note claims a future `session_id` "would collapse this same-day lookup into something simpler," i.e. expected `session_id` to replace the `patient_id + date` fee-dedup check. `specialty-decision-log.md` **Entry 2** already concluded the opposite: "a session table would not replace the existing `patient_id + date` fee-dedup scoping… that check stays exactly as designed, independent of whatever session concept gets built."
- **Resolution (already reached in-source):** Entry 2 wins; `handover-index.md`'s note is **stale**. WIRING-02 "flagged, not fixed."
- **Recommendation (AI):** correct `handover-index.md`'s standing note to match Entry 2 (a direct, one-line edit; the fee-dedup scoping stays `patient_id + date` per mvp-index confirm-answer 3).

## §5 · WIRING-02 (Sep 2026) vs R22/R23 (atomic issuance) — **the main contradiction**
- **Conflict:** R22/R23 lock *one* atomic issuance (care + fees + invoice + lines, or none). WIRING-02 Entry 28 (R94) proposes **two** back-to-back atomic RPCs (session-commit, then invoice-commit), justified by Entry 8's decoupling of the invoice boundary from the session boundary.
- **Status:** Entry 27–30 are all **OPEN — pending owner sign-off**, and were **never appended** to the live `specialty-decision-log.md` (the drafting mount was read-only). The log's own entries 27/28 are a *different* numbering ("Visit vs treatment_events boundary" / "Session/invoice timing") than WIRING-02's drafted 27–30 — so the drafted entries have not been merged into the log's numbering.
- **Recommendation (AI):** do **not** treat WIRING-02 as settled. Route Entry 28 to roadmap **Session S-C** for an explicit owner call (see B-05). Until then R22/R23 remain the authority (one atomic issuance); WIRING-02's two-RPC shape is a proposal. Entries 27/29/30 are lower-stakes and can be accepted or declined in the same session.

## §6 · ID-namespace collisions (two, both dangerous)
1. **Audit `A`-IDs:** `audit-2026-10-24/architecture-decisions.md` uses **A01–A12** for its *mechanism* audits; `UNRESOLVED_AND_AUDIT_REGISTER.md` uses **A01–A11** (A13 parked) for the *implementation* audit workstreams. **The two A-01s are different things** (e.g. Oct-audit A01 is a billing-operations/concurrency item; register A01 is the `extra_fees` DDL).
2. **`Q`-numbers:** the October audit's business questions are **Q01–Q15**; the November package questionnaire is **Q01–Q40** (S30–S32). **Q01 means "covered-only zero invoice" in the package set but something else in the Oct audit.**
- **Recommendation (AI):** qualify every A- and Q-citation with its source file (e.g. `reg-A01`, `audit-A01`, `pkg-Q01`, `audit-Q01`). Optionally rename one namespace (the Oct audit's A-IDs → `M01–M12` for "mechanism") to kill the collision at the source. Do not silently merge them.

## §7 · `payments-and-settlement.md` "reception in a later MVP phase" vs S37 §9/§22
- **Conflict (residual phrasing):** S24 originally placed reception in a "later MVP phase." S37 §9 and §22 **supersede** that: MVP is admin-only; reception + its RLS is the first *post-MVP* addition. The topic page already carries the superseding language in its Delivery-phase section, but one residual sentence in an earlier section still reads as if reception could land inside MVP.
- **Recommendation (AI):** prune the residual "later MVP phase" phrasing in `payments-and-settlement.md` to "post-MVP (S37 §9/§22)." Pure word-level fix; the decision is already settled.

## §8 · `plans/demonstrable-demo/` — a *third*, narrower scope that must not be conflated with the full product
- **Observation (not a contradiction):** the demonstrable-demo plan (P00–P18, 268 tasks) is a **synthetic, one-clinic, admin-only demo slice** that *excludes* package-bearing records, partial/split collections, waivers, refunds, and standalone care from the demo path (its §2 boundary table). It is **not** the full clinic MVP. Its F01–F25 deferred backlog is the *whole-project* post-demo list.
- **Recommendation (AI):** keep the three layers explicitly separated in all future docs: **(1) demo slice** (demonstrable-demo plan), **(2) full clinic MVP** (topic pages + backlog B-items), **(3) post-MVP** (B-17–B-24, F-list). The roadmap (next file) respects this separation.

## §9 · Gaps (things no accessible source settles)
| Gap | Why it matters | Where it lands |
|---|---|---|
| No operational DB / deployment state | The readiness assessment must assume a **fresh** target schema; A10 "migration vs legacy" resolves to "fresh, no backfill" (B-11). | BACKEND_READINESS §blocked. |
| No live RLS/roles deployed | `v1_allow_all` is the known state; admin-only RLS is un-built (A07). | B-06. |
| Procedure-selector ↔ Module 2 comparison unfinished (R84) | The 23 Nov record says it is open; A13 deselection default is documented but un-finalized. | B-12. |
| Upgrade review "end of month" calendar-vs-30-day (R92/T017-U04) | Transcript leaves the formula ambiguous; S27/S30 anchor to start date but don't explicitly close the calendar-month question. | B-15 area; S-D. |
| Owner-call-02 T043 retrospective rate & T075–T089 bulk settlement (R89/R90) | Two owner-stated behaviors with no matching settled rule; one conflicts with R40 immutability. | B-15, B-16. |
| Refund *accounting* (module exists in scope, design not reconciled) | F06/B-18: admin-only refund with mandatory reason is settled as *behavior*; the exact ledger entries are not. | B-18. |

## §10 · Source-inventory hygiene (provenance)
- S01–S37 are archived with byte sizes + SHA-256 in the reconciliation manifest; the 13 package records (S25–S37) reconcile the package domain through 5 Nov 2026 and **close the 40-question package questionnaire**.
- `dump/` originals (S15, S16) are **retained**, not moved; S10–S14/S34–S37 were moved byte-for-byte. The manifest's "moved" rows mean the *current* path is `history/`, the dump original still exists.
- **Inaccessible:** live remote default branches were not fetched in this pass (read-only refresh not performed); historical chat sessions not mirrored into `dump/`/`study/` are not available; `sql-engineering-clinic` M12 gates G1–G8 are all "not assessed" (no learner attempt).
- **Recommendation (AI):** record, in the PR description, that remote-live and session-transcript evidence was not re-verified in this pass. Note on the two recent docs commits: `5f8a3ca` and `ccb5512` were unpushed at investigation start but reached `origin/main` before the PR opened, so the PR diff is scoped to this folder only.

# Decision register

This register is the reconciliation deliverable #1. It (a) classifies the existing **R01–R82** rows of `study/module_2/decisions/reconciliation-2026-10-27.md` into the six status classes the owner requested, distinguishing provenance (explicit user decision / AI recommendation / inferred requirement / implementation behavior), and (b) adds **R83+** rows for consequential material found outside R01–R82.

The authoritative source-of-truth wording lives in the six topic pages and the register itself; this document does not re-argue settled rules — it classifies and extends them. Every "Current status" value below is quoted from the source, not reinterpreted.

## Status classes used here

| Class | Meaning |
|---|---|
| **Settled** | Explicit owner decision (or owner-confirmed direction) with stable wording. LOCKED/CLOSED in source. |
| **Unresolved** | Open engineering audit or open question; implementation not approved. AUDIT REQUIRED / OPEN / PROVISIONAL in source. |
| **Contradictory** | Two accessible sources disagree and the conflict is not yet dispositioned by an owner. |
| **Obsolete** | Superseded by a later explicit decision; retained for traceability only. |
| **Missing** | A consequential choice that no accessible source settles. |
| **Deferred** | Explicitly post-MVP or explicitly parked. |

---

## Part A — R01–R82 classification

Full row text (status, interpretation, evidence) is in [reconciliation-2026-10-27.md §Decision register](../study/module_2/decisions/reconciliation-2026-10-27.md#decision-register). The table below gives each row's provenance and this pass's status class. "Provenance" labels who made the call.

### Catalog (R01–R03, R06, R10, R12, R80)
| ID | Provenance | Class | Note |
|---|---|---|---|
| R01 one-clinic MVP | explicit user | Settled | R03 (branch overrides) = Deferred. |
| R02 prices/availability in `services` | explicit user | Settled | |
| R03 sparse branch overrides | inferred (future) | Deferred | Not contracted; missing-row/fallback rules unselected (Missing, future). |
| R06 no negotiated-rate engine | explicit user | Settled | |
| R10 catalog-only service identity; admin-only add/edit; D01 name immutability | explicit user (Q07/S20, S37 D01) | Settled | Backend enforcement = Unresolved (A07). |
| R12 append-only catalog additions | explicit user | Settled | |
| R80 admin-only catalog price/availability (Q07) | explicit user | Settled | |

### Clinical records (R04, R05, R07, R08, R11, R25, R26, R27, R28, R29, R30, R68, R70, R82)
| ID | Provenance | Class | Note |
|---|---|---|---|
| R04 flat-fee per complaint-visit | explicit user | Settled | |
| R05 bundled procedures = clinical records only | explicit user | Settled | |
| R07 manual ROUTINE/REHAB classification | explicit user | Settled | |
| R08 classification permanent | explicit user | Settled | Closure/lifecycle = Deferred (A05 parked, R70). |
| R11 complaint courses reference catalog | explicit user | Settled | |
| R25 distinct lines per complaint + standalone + fee | explicit user | Settled | |
| R26 standalone occurrence independent | explicit user | Settled | |
| R27 no complaint link on standalone | explicit user | Settled | |
| R28 mandatory body region | explicit user | Settled | Storage (enum vs lookup) = Unresolved (A03). |
| R29 service_id + join, no name snapshot (Q06) | explicit user | Settled | Exact DDL = Unresolved (A03). |
| R30 no deletion/retroactive correction | explicit user | Settled | |
| R68 shared anatomy representation | AI recommendation | Unresolved | Audited. |
| R70 complaint closure/inactivity | — | Deferred | A05 parked; default "active indefinitely." |
| R82 aliases = catalog metadata | explicit user | Settled | Exact representation = Unresolved (A03). |

### Examinations / fees (R13–R20, R69, R76)
| ID | Provenance | Class | Note |
|---|---|---|---|
| R13 no appointment module | explicit user | Settled | |
| R14 no new-complaint exam-fee trigger | explicit user | Settled | |
| R15 fee-only checkout, no dummy care | explicit user | Settled | DDL = Unresolved (A01). |
| R16 calendar-day recency; therapy/fee-only reset | explicit user | Settled | SQL/timezone = Unresolved (A04). |
| R17 fee bands ₹350 / 0–9 ₹0 / 10–29 ₹150 / 30+ ₹350 | explicit user | Settled | |
| R18 fees are billing terms, not clinical records | explicit user | Settled | |
| R19 independent `extra_fees` events | explicit user | Settled | DDL = Unresolved (A01). |
| R20 fee calc inside atomic issuance | explicit user | Settled | |
| R69 fee representation | explicit user | Settled (business) | DDL = Unresolved (A01). |
| R76 auto fee on Create Invoice (Q03) | explicit user | Settled | |

### Checkout / invoices (R21–R23, R24, R31–R35, R60–R61, R63, R74, R77, R79)
| ID | Provenance | Class | Note |
|---|---|---|---|
| R21 clinical preview, fees on returned invoice (Q05) | explicit user | Settled | |
| R22 atomic issuance (care+fees+invoice+lines or none) | explicit user | Settled | **Contradictory** with WIRING-02 Entry 28's two-RPC split — see Part C / DOC report §5. |
| R23 no clinical-first path | explicit user | Settled | |
| R24 issuance and settlement separate transactions | explicit user | Settled | |
| R31 immutable line snapshots | explicit user | Settled | |
| R32 zero-total only in 2 validated cases | explicit user | Settled | |
| R33 covered visits keep zero lines | explicit user | Settled | DDL = Unresolved (A06). |
| R34 typed source FKs, one logical source/line | AI working default | Unresolved | Provisional; DDL = A06. |
| R35 once-per-occurrence uniqueness | explicit user | Settled | DDL = Unresolved (A06). |
| R60 disable submit, preserve form | explicit user | Settled | |
| R61 idempotency key/hash provisional | AI recommendation | Unresolved | A08. |
| R63 no post-issuance mutation | explicit user | Settled | |
| R74 covered-only Mark-as-paid (Q01) | explicit user | Settled | |
| R77 Q04 correction | explicit user | Settled | |
| R79 Q05 fee visibility | explicit user | Settled | |

### Payments / settlement (R36–R61 subset, R75, R81)
| ID | Provenance | Class | Note |
|---|---|---|---|
| R36 PAID/WAIVED terminal; zero-total settlements | explicit user | Settled | |
| R37 four states (Q02/S21 rename) | explicit user | Settled | R75 = Obsolete (PENDING/DUE superseded). |
| R38 admin-only now; reception post-MVP | explicit user (S37 §9/§22) | Settled | RLS = Unresolved (A07). |
| R39 repeated positive receipts | explicit user | Settled | |
| R40 admin-only waiver | explicit user | Settled | |
| R41 no over-collection under concurrency | explicit user | Settled | Enforcement = Unresolved (A07). |
| R42–R44 Cash/UPI only; split = separate rows | explicit user | Settled | |
| R45 one invoice per payment row | explicit user | Settled | |
| R46 server timestamps, no backdating | explicit user | Settled | |
| R47 recorded_by from auth identity | explicit user | Settled | FK integration = Unresolved (A07). |
| R48–R50 positive paise; immutability; ON DELETE RESTRICT | explicit user | Settled | DDL = Unresolved (A07). |
| R51–R55 final whole-balance waiver metadata | explicit user | Settled | DDL = Unresolved (A07). |
| R56 discount via waiver, not reprice | explicit user | Settled | |
| R57–R59 derived money; no receipt artifact; success only after save | explicit user | Settled | Views/indexes = Unresolved (A09). |
| R75 PENDING/DUE labels | — | Obsolete | Superseded by S21/R37/R81. |
| R81 UNPAID/PARTIALLY_PAID/PAID/WAIVED | explicit user | Settled | |

### Packages (R62, N26/N32/A11)
| ID | Provenance | Class | Note |
|---|---|---|---|
| R62 10/26 offerings; 10→26 upgrade formula; Day-30; terminal parent; +16; cap copy; one upgrade finality; calculated-zero Mark-as-paid | explicit user (S25–S37) | Settled | **MVP shipping of upgrades = Unresolved/Conditional** (S34 §6, A11/N51 — bounded engineering effort + concurrency guards + no double-upgrade + server-controlled price/date). DDL = Unresolved (A11). |

### Cross-cutting / process (R64–R67, R71–R73, R78)
| ID | Provenance | Class | Note |
|---|---|---|---|
| R64 conditional future correction/voiding safeguards | explicit user | Deferred | |
| R65 vitals/alerts/timeline historical disposition | — | Unresolved | A12/N09–N11 audit. |
| R66 legacy ledger semantics; no join multiplication | — | Unresolved | A09/A10. |
| R67 schema-wide reference ownership | — | Unresolved | A02. |
| R71 session closed; audits/packages open | explicit user | Settled (boundary) | |
| R72 DDL/RPC/RLS/migration all unfinished | — | Unresolved | A01–A11. |
| R73 process/evidence limits | — | Settled (process) | |
| R78 current decision authority | — | Settled (meta) | |

**Net for R01–R82:** the commercial/business layer is **Settled** through S37 (5 Nov 2026). The implementation layer is **Unresolved** and is carried by A01–A11 (see `UNRESOLVED_AND_AUDIT_REGISTER.md`). Two rows are **Obsolete** (R75; and, as a phrase, S24's "reception in later MVP phase" — see DOC report §5). No R-row is left genuinely **Missing** at the business level; the **Missing/Contradictory** cases are all in the implementation and integration layers (Part B/C).

---

## Part B — New rows not in R01–R82 (business/workflow decisions that postdate or sit outside the register)

These are real decisions the owner made that R01–R82 does not carry. Each is cited to its own source.

| ID | Decision | Provenance | Class | Evidence |
|---|---|---|---|---|
| R83 | **Procedure-selector workflow** (grouped complaint queue, working-vs-applied selections, 4-suggestion shortlist, individual + bulk Repeat Previous, 10s Reset, sessionStorage draft, treatment-day rollover) | explicit user (22–23 Nov answers) | Settled (frontend workflow) | [procedure-selector.md](../decisions/frontend-workflows/procedure-selector.md) |
| R84 | **Procedure-selector "comparison with Module 2" is incomplete** — not yet reconciled against clinical-records.md / A13 | explicit user (documented gap) | Unresolved / Missing | procedure-selector.md §Purpose & §Decision history |
| R85 | **Six MVP confirm-questions answered**: packages sold today (yes), "settles weekly" (no—close unconfirmed), lapse gap patient-wise (yes, `patient_id` scope), 3-branch pricing (yes: 1 main + 2 machine-only), specialty-no-complaint (rare-of-rare→placeholder), retail (real but defer) | explicit user | Settled | [plans/mvp/mvp-index.md](../plans/mvp/mvp-index.md) (working tree) |
| R86 | **Standing meta-rule**: confirmed-real-but-rare → do not pre-build unless deferral forces a hard, lossy migration | explicit user | Settled (meta) | mvp-index.md §Standing rule |
| R87 | **`clinics.consultation_fee_first/subsequent` obsolete; four-bucket `visits` money columns; `GAP_RETURN` third visit state** | inferred requirement (Aug schema work) | **Contradictory/Obsolete** vs S23 fee model | [schema_status_map.md](../docs/schema/schema_status_map.md) §1 — pre-S23; needs disposition. See DOC report §4. |
| R88 | **`package_day_waivers`, `clinic_closures`, `recurring_closed_weekdays`, `patient_rate_overrides`, `visits/package override_status` three-state CHECK** | inferred requirement (Aug) | Obsolete | schema_status_map.md §1 — superseded by S29–S37 package model (no freeze/pause, no day-waiver table; per-patient rate fields on `patients` replaced the override table). See DOC report §4. |
| R89 | **Owner-call-02: retrospective package-rate calculation across 30+10+5 days (T043)** | explicit user, unreconciled | **Contradictory** | [call-02 transcript](../study/module_2/decisions/upcoming/clinic-owner-call-02-english-transcript_2026-11-05_22-22-25_IST.md) T043/U12 — uses 30 treatment days vs 26-visit entitlement; conflicts with locked package pricing. Owner decision needed. |
| R90 | **Owner-call-02: bulk/consolidated settlement of many unpaid invoices at a concession (T075–T089, F16)** | explicit user, unreconciled | **Missing/Unresolved** | call-02 §10–§12 — no bulk-settlement mechanism exists; "patient-level settlement" explicitly rejected as unsound. Deferred as F16. |
| R91 | **Owner-call-02: no advance-discount module; concession only at settlement (T060)** | explicit user | Settled (consistent) | call-02 §8 — aligns with R56/R52 (issue standard, waive residual). Not a conflict; recorded for completeness. |
| R92 | **Upgrade review "end of month" anchor ambiguity (T017/U04)** — 30 days from original start vs calendar month-end | explicit user, unresolved | Unresolved | call-02 T017; largely addressed by S27/S30 (review clock anchored to start date, T or T+1), but the transcript's calendar-vs-30-day question is not explicitly closed. |

---

## Part C — Open integration-layer rows (WIRING-02, still sign-off pending)

These were drafted by an AI integration proposal and are **not** owner-approved. They are the principal **Unresolved** architecture rows for the frontend↔backend integration. All four are OPEN pending owner sign-off, and none was ever appended to the live `specialty-decision-log.md` (drafting environment was read-only). See [DOC report §5](DOC_RECONCILIATION_REPORT.md).

| ID | Decision | Provenance | Class | Note |
|---|---|---|---|---|
| R93 (W02-27) | Deferred invoice trigger is a validation-mechanism choice, not a client-call-pattern choice; RPC + deferred trigger compose | AI recommendation | Unresolved | Entry 13's trigger stays; RPC composition is the new claim. |
| R94 (W02-28) | **Two coordinated atomic RPCs**: session-commit (session+visits+visit_services+treatment_events+links) and invoice-commit (invoices+lines) — not one, not progressive | AI recommendation | **Contradictory** with R22/R23 | R22 says care+fees+invoice+lines commit atomically in ONE issuance. Entry 28 splits clinical and billing into two back-to-back RPCs, justified by Entry 8's invoice/session decoupling. **This is the single most important open architecture question** — see roadmap Session S-C. |
| R95 (W02-29) | Generated identifiers return via the write's own response; real-time scoped to Daily Ledger only, refetch-on-focus first | AI recommendation | Unresolved | Consistent with R58 (no receipt artifact) and A09. |
| R96 (W02-30) | Per-rule-family SQLSTATE codes via `raise ... using errcode`, one central frontend translator | AI recommendation | Unresolved | Resolves the "P0001 + message matching" fragility flagged in [frontend repo](../..//clinic-demo) backend-schema-iterations drift. |

**Resolution owner for Part C:** the owner. No AI row in Part B/C is treated as settled.

---

## Part D — Out-of-scope (recorded, not reconciled here)

| Item | Why out of scope |
|---|---|
| `sql-engineering-clinic` M12 capstone | Independent SQL-curriculum capstone (pedagogical toy contract: one-invoice-per-checkout, unit quantity, A/B/N lab entitlement). Authoring provenance 2026-11-26; gates G1–G8 all "not assessed"; no learner attempt or SQL execution recorded. Its toy contract is a *deliberate* simplification and is **not** authority for the clinic product. Excluded per owner directive. |
| Live Supabase/Postgres deployment | No operational database exists; nothing deployed. The October audit's "no runnable target SQL / no disposable environment" still holds. |
| GitHub PR/issue threads on `clinic-demo-be` | Backend repo has zero PRs; it holds docs, decisions, and model checks only. |

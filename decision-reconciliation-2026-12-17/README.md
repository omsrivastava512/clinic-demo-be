# Decision-reconciliation pass — 17 December 2026

This folder is the output of a full decision-reconciliation investigation of the clinic backend. It recovers, reconciles, and organizes all consequential backend and database decisions recorded across `omsrivastava512/clinic-demo-be`, `omsrivastava512/clinic-demo`, and `omsrivastava512/sql-engineering-clinic`, establishes source provenance and chronology, and surfaces what must be settled before backend implementation begins.

**No schema, migration, or application code is created or modified by this folder.** It is documentation only, delivered through a PR to `main`.

## Reading order

1. [DECISION_REGISTER.md](DECISION_REGISTER.md) — every consequential decision with provenance, evidence, and status class (extends the R01–R82 register and adds R83+ rows for material not previously in it).
2. [OPEN_DECISION_BACKLOG.md](OPEN_DECISION_BACKLOG.md) — what still needs a decision, prioritized P0–P3, with context, dependencies, consequences, alternatives, and a clearly-labeled recommendation.
3. [DOC_RECONCILIATION_REPORT.md](DOC_RECONCILIATION_REPORT.md) — concrete contradictions, obsolete material, and gaps found across the source set, each with the two sources in conflict and a recommended disposition.
4. [DECISION_RESOLUTION_ROADMAP.md](DECISION_RESOLUTION_ROADMAP.md) — six dependency-ordered discussion sessions that close the open backlog. Sessions are proposals; no session makes a consequential decision alone.
5. [BACKEND_READINESS_ASSESSMENT.md](BACKEND_READINESS_ASSESSMENT.md) — what is ready, what is blocked, what is post-MVP, and which decisions must precede any schema/migrations/API work.

## Source authority (verified during this pass)

| Tier | Source | Standing |
|---|---|---|
| 1 | `study/module_2/decisions/` — README, six topic pages, `reconciliation-2026-10-27.md` (S01–S37, R01–R82, N01–N53, Q01–Q07, PC08) | Current settled business policy through S37 (5 Nov 2026). Authoritative. |
| 1b | `study/module_2/decisions/UNRESOLVED_AND_AUDIT_REGISTER.md` | Open engineering audits A01–A11, legacy N09–N11/N23, parked A05/A13, post-MVP deferrals; recommended resolution sequence. |
| 2 | `plans/frontend-backend-wiriing-proposal.md` (WIRING-02) | Integration-layer proposal (Sep 2026). Drafted specialty-log entries 27–30 are **OPEN pending sign-off** and were never appended to the live log (read-only filesystem at drafting time). |
| 3 | `audit-2026-10-24/architecture-decisions.md` + `issue-register.md` | Senior-level mechanism audit; A01–A12 audit IDs (note: these collide with register A01–A11 IDs — see DOC_RECONCILIATION_REPORT §6). O01–O21 business questions; its Q01–Q15 numbering collides with the November package Q01–Q40. |
| 4 | `study/module_2/decisions/upcoming/clinic-owner-call-02-english-transcript_2026-11-05_22-22-25_IST.md` (staged, untracked) | Owner-call evidence. T043 (retrospective package-rate calculation) and T060 (no advance-discount module) conflict with approved records and are retained for owner decision; the transcript does not displace approved rules. |
| 5 | `docs/schema/supabase_migration.md` (Jul 23), `schema_status_map.md` (Aug 30), `idempotency_retry_audit.md` (Oct 17), `dump/` logs | Historical drafts / source evidence only. None is an approved production schema. Superseded by Tier 1 where they differ. |
| 6 | `plans/mvp/mvp-index.md` (working-tree local) | Six confirm-questions answered directly by the owner; the committed copy on `main` is stale for those answers. The standing rule "confirmed-real-but-rare ⇒ do not pre-build" is the governing meta-rule for scope calls. |
| — | `sql-engineering-clinic` M12 capstone | Independent SQL curriculum capstone. Not part of this product; excluded. |

**Inaccessible during this pass:** live Supabase/Postgres (no operational database exists — the October audit's "no runnable target SQL or disposable PostgreSQL environment" finding is still true), GitHub PR/issue discussions on the backend repo (the backend repo has zero PRs; it holds docs, decisions, and model checks only), and any historical chat session not mirrored into `dump/` or `study/`.

## Standing constraints honored

- No consequential product or architectural decision is made on the owner's behalf. Every recommendation in this folder is labeled as an AI recommendation; the owner decides.
- No schema, migration, or application-code changes.
- No exhaustive correctness audit of the obsolete legacy SQL — `supabase_migration.md` is sampled only for the specific defects named in DOC_RECONCILIATION_REPORT §4.
- No SaaS expansion. Every deliverable stays scoped to the one-clinic, admin-only MVP. Reception role, refunds build, multi-branch pricing, retail, and bulk settlement are flagged post-MVP only.
- No generic checklists. Every open item cites the specific source and the specific unresolved question.
- Existing authoritative documentation is reused: the register extends R01–R82 and the roadmap reuses the audit register's own recommended sequence (A01+A03 → A06+A02 → A07+A09 → A04+A11 → A08+A10), reordering only to fold in the WIRING-02 sign-off points and the owner-call conflicts.

## Baseline inspected

- `clinic-demo-be` local `main` = `ccb5512`. At investigation start this was 2 commits ahead of `origin/main` (`99aa13c`): `5f8a3ca` (procedure-selector records), `ccb5512` (demonstrable-demo refresh). By the time the PR was opened `origin/main` already contained both, so the PR diff holds only this folder's six files.
- Modified tracked files in the working tree, left uncommitted: `AGENTS.md` (conversation-freshness section added), `plans/mvp/mvp-index.md` (six confirm-answers recorded), `study/business_logic/speciality_and_invoice/DISCUSSION.md`, `study/module_2/DISCUSSION_2.md`.
- Untracked (verified via `git status` on 17 Dec): `audit-2026-10-24/*`, `docs/schema/idempotency_retry_audit.md`, `dump/*`, `study/module_2/decisions/upcoming/*` (owner-call-02 transcript), one earlier transcript parked under `history/`, plus scratch/TODO files (`TODO.MD`, `extractChatGPT.js`, `plans/You.txt`, `plans/running log 2.txt`, `plans/ux_design_audit.md`, `plans/procedure-logger-v1-session-bar.html`, `scrap 7th aug.md`, `study/module_2/TODO*.md`). `plans/demonstrable-demo/` is **tracked** — refreshed by `ccb5512` on `main`, clean in the working tree.
- `model-checks.cjs` logical-model tests: 26/26 pass locally. These are logical checks, not PostgreSQL validation.

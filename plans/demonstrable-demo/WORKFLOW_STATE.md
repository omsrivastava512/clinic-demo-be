# Clinic demo — delivery and learning state

**Updated:** 16 December 2026. **Workflow:** `$delivery-learning-cycle`.

Installed skill: [SKILL.md](C:/Users/HP/.codex/skills/delivery-learning-cycle/SKILL.md). If a session has not discovered the skill by name, explicitly ask it to read that file and resume this record.

This is the active progress record, separate from the proposed plan and its unchecked execution tasks. The user's green light authorized creating the reusable workflow and this record. It did not approve D01–D25, an implementation slice, code changes, migrations, deployment, or Git mutations.

## Current checkpoint

| Field | Value |
| --- | --- |
| Plan | C:/Github/clinic-demo-be/plans/demonstrable-demo/README.md |
| Slice | S02 revised, step 1 — Separate clinic demo entrance |
| Task IDs | Registration entry portion of P05.06 |
| State | BUILD |
| Status | WAITING_FOR_HUMAN |
| Pending human action | Approve the transition to PRACTICE. Om confirmed the 2 PM jump lands correctly and scanning can continue. The walkthrough is complete. |
| Next transition | PRACTICE on approval. The next proposed implementation is the P05.06 registration handoff. |
| Approved scope | Separate /clinic layout with existing mock ledger, catalogue launch link and return link. |

**16 December refresh:** This documentation refresh does not advance the workflow or approve a new slice. The last recorded pending transition remains PRACTICE; confirm the checkpoint with Om when resuming. Om has since said he wants meaningful hands-on implementation rather than AI automatically owning the ledger-to-registration integration. The exact ownership and scope for that future integration have not been approved. For the separate procedure-selector redesign, Om proposed an AI-built visual skeleton without attached state or behavior, with Om implementing the behavior; this is a proposed future division, not authorization to build or a change to the current slice.

### S02 proposal

**Superseded presentation:** Om tested the prototype and requested removal of the table-body replacement. TableBody and PatientSearch were restored to commit 01a8330; reusable phone prefill remains in the intake form. The implementation described below is historical.

Reuse NewPatientIntake and the existing ledger selection callbacks. On explicit registration by click or keyboard, show the form in place in the ledger area. Carry the current cleaned query into the editable name or phone field, including a partial mobile number. Cancel returns to ledger search with the query retained. A modal is an alternative with additional focus and dismissal handling. The search currently alerts and clears its input; the form currently initializes a name only.

Proposed frontend scope: ledger/components/PatientSearch/index.tsx, ledger/components/TableBody.tsx and patient/NewPatientIntake/index.tsx under src/features, with local handoff state and no new route or dependency. AI owns the wiring and browser checks. Om reviews the partial-phone-to-editable-field and cancel experience. Check both input types, mouse and keyboard entry, cancel/reopen with a different query, and the existing-patient action. Saving a patient, post-save actions and Om's later patient-to-complaint integration are separate.

## Scope and ownership — historical context

- **Ownership.** Om supplied the typing/navigation rule and retains the later implementation that carries the selected patient into complaint loading. AI traces the prototype and explains alternatives. Om owns the next workflow decision. No coding exercise or runtime check has taken place.
- **Confirmed by Om.** The ledger shows how many patients were treated today and supports search by name/mobile. While typing, Enter leaves the search untouched at any length. Arrow navigation explicitly activates an option. Enter then chooses the highlighted patient or Register New Patient, including with zero matches. Mouse selection works for both. Provide dedicated and search-driven registration, with editable name or mobile prefill where appropriate. Selecting an existing patient leads to today's complaint selection with their existing complaints and relevant previous-visit complaints/services available. The intended wording is “New Complaint Added.”
- **Reported and source evidence.** Om observed a refresh after two characters. The main search form has no submit handler. The input returns early for short queries, auto-highlights registration on zero matches, and can retain an old index across edits. Both choices end in alerts. The intake example hardcodes “Arjun.” Adding a catalog title creates a local item. No browser observation by AI this session. Related plan coverage: patient search keyboard task P05.06, duplicate-name/shared-phone check AC-016, and keyboard journey check AC-125.
- **Existing policy.** A patient complaint references a catalog entry and carries a permanent clinician-assigned Routine/Rehab category. Anatomy is derived through the catalog in the current design; a required left/right field is unconfirmed. Registration, complaint creation and recording performed care have different effects. Complaint save timing is still proposed in DECISIONS.md under D09.
- **Original source.** [Om's complete workflow review](ledger-workflow-review-2026-11-18.md) preserves the original attachment verbatim, including its examples, alternatives and unanswered questions.
- **Registration clarification from Om.** Multiple entry points open the same form. From ledger registration, continuing toward treatment is the preferred default. Examination followed by treatment and examination with treatment deferred must both be supported by the clinic application. Registration alone is possible and has little expected operational value. Om estimates 80–90% start treatment on the first visit, around 20% may defer therapy after examination, and approximately 99% incur an examination fee. These are unverified estimates. Om identified missing frontend access to examination-only billing.
- **Billing dependency.** [Approved examination-fee rules](../../study/module_2/decisions/examination-fees.md) already allow fee-only checkout, with the backend determining the charge at invoice issuance. Registration alone does not issue an invoice. First fee-only attendance followed by next-day therapy incurs no second examination fee. Om approved one frontend entry point using the same checkout and fee rules in the first demo, scheduled with checkout.
- **Ledger registration.** Om selected two actions after successful registration: Continue to treatment and Examination-only checkout. The first destination (selector or creation form), presentation of registration, and general-entry profile redirect remain open. Compare separate complaint creation, inline fields and a compact form from the selector later.
- **Proposed first BUILD (patient search keyboard behavior, part of P05.06).** AI adapts the existing ledger PatientSearch/index.tsx and SearchInput.tsx only, after refreshing the frontend baseline. Preserve mouse actions and existing prototype callbacks. Om tries a no-match search, presses Enter while typing, then uses an arrow and Enter to choose registration. Also check short input, matching patient and edited highlight. His later saved-patient-to-complaint integration remains reserved. This local interaction can be checked on mock data independently of persistence.
- **Parked proposals.** Number keys toggle today's complaints and Ctrl+Enter advances; evaluate typing conflicts and stable numbering. Prior-visit indicators and editable reuse across today's selected complaints need a definition of previous attendance, complaint matching, unavailable services and review before recording care. Procedure Selector replacement is a separate discussion. Its prototype is unapproved.
- **Search clarification approved by Om.** Editing the query clears the highlighted option and restores typing behavior. Enter then leaves the query intact until arrow navigation resumes. Display a failed lookup distinctly from a successful lookup with zero matches.
- **Review questions.** Preserve identity when patients share a name or phone. Decide how a late response for the previously selected patient is discarded. Establish which completed event qualifies a patient for today's ledger count.
- **Decisions:** The examination-only demo scope is approved. Other engineering recommendations remain proposed unless separately approved. Workflow approval is not approval of their implementation recommendations.
- **Excluded:** clinic implementation, migration/deployment, Git operations, PR/issue changes and unrelated portfolio edits during setup.

## Progress and evidence

| Track | Current result | Evidence |
| --- | --- | --- |
| Planning package | Created in the earlier scoping task | README, EVIDENCE, DECISIONS, TASKS, ACCEPTANCE |
| Workflow setup | Skill installed and this record initialized; not a completed delivery slice | User's “sounds perfect. green light.” authorized setup; installed files hash-match the reviewed source |
| Demo implementation | S01 keyboard subset implemented | Om prevented form submission. AI reset the highlight on qualifying edits and ignored selection with no active option. |
| Application acceptance | NOT RUN | ACCEPTANCE contains future scenarios, not runtime results |
| Human learning exercises | S01 walkthrough performed | Om explained why Enter with 1 or 123 does nothing while typing and why arrow navigation highlights registration on zero matches. |

Setup validation: frontmatter, UI metadata, state coverage, initial state and whitespace checks passed. The bundled Python validator could not execute because the configured Python launcher is inaccessible. Transition rules were manually reviewed for questions versus approval, pending human work, verification returns and resume behavior; a real delivery-cycle trial remains pending. This skill provides instructions and a progress record, not mechanically enforced tool permissions.

## Repository checkpoint and limits

- 16 December read-only refresh: backend local `main` and live `origin/main` matched at `5f8a3ca` before this documentation commit. Frontend local `codex/clinic-intake-integration` and live `origin/main` matched at `ea840ac`; frontend had an untracked `output/` directory. Backend has other uncommitted changes outside this demo record. These observations are snapshots, not guarantees about later revisions.
- Current frontend source still calls a mock alert when Register New Patient is selected. `NewPatientIntake` accepts `initialName` and `initialPhone`; the ledger-to-registration handoff is not established by those props alone. No browser or application tests were run during this refresh.
- The second owner-call transcript and retry audit referenced in EVIDENCE remain untracked local files at this checkpoint. They are not included in this demo documentation commit. Their absence on another checkout limits those evidence links.

- 21 November refresh. Frontend PR #99 is merged at live main `72237db`. Local `codex/clinic-intake-integration` is two commits ahead and zero behind, with Intake redesign `0e1d2f1` and typed DOB/referral scrolling `401e897`. The latter passed build, 17 tests, targeted lint and Chrome checks in an isolated snapshot. Other local edits remain outside those commits. Backend local and live main match at `99aa13c`.
- Next proposed handoff (P05.06). On /clinic, the existing Register new patient selection still shows a mock alert and clears the query. Reuse NewPatientIntake with an editable name or partial mobile prefill. Cancel should preserve the query and restore focus. Check both mouse and keyboard during the next slice, plus existing-patient selection. Agree the form presentation in PREPARE. The earlier table-body replacement was superseded. Patient persistence and Om’s P07 patient-to-complaint implementation remain separate.
- DOB scope. Om selected required DOB for the current intake prototype. P06.02 still describes optional DOB for the persisted demo and needs reconciliation before that task.

- 18 November refresh: backend main `69cfca4` and frontend main `e2c2f4d` each match live origin/main (0 ahead, 0 behind). Backend advanced by the plan-only commit since setup. No backend PRs returned. Frontend #94 merged, #95–#98 open. #98 head `8049c91` adds form submit prevention alongside styling across a 79-file PR. Main already handles Enter for eligible suggestions in PatientSearch. Runtime remains untested.
- Both clinic trees contain pre-existing local work. Frontend tracked edit is in ClinicalTimeline; search sources match HEAD. Portfolio `4c30ecd` is 1 ahead, 0 behind its live origin/main. Earlier setup snapshot follows.

- Backend local HEAD and live origin/main verified at `33f6b38d812ae3530bb827e4a331e1de3b7739df` during setup. Existing unrelated modified/untracked work remains in place.
- Portfolio local HEAD remains `4c30ecd`; its newer uncommitted `site.config.ts` bio changes are user work and outside this setup. No new claim about portfolio remote divergence is made here.
- Existing clinic plan and upcoming transcript remain present. This setup does not reconcile clinic policy or replace EVIDENCE's source authority.
- Frontend Git cleanliness and deployed database remain unverified. Refresh applicable repository/remote evidence before proposing implementation; this checkpoint is not execution authorization.

## Session protocol

Read this record before resuming. Announce slice/state/status and the pending human action. Execute only the current state; completing it does not authorize the next. Record the checkpoint and end the turn while awaiting the human. Natural-language approval of a clear pending transition is sufficient; questions, praise and silence are not approval.

On resume, read the [18 November ticket follow-up](EVIDENCE.md#18-november-2026-ticket-follow-up) and check the current task and acceptance criteria before continuing the selected slice.

Record implementation and learning progress separately. Re-read before updates to avoid overwriting another session's newer work. Preserve prior checkpoints and decision provenance; do not store secrets or fabricate evidence.

## Checkpoint history

Earlier step 1 build evidence: Om approved starting the separate entrance. AI added the catalogue header link, sibling route and clinic page. Production build and 17 tests passed; Chrome at 390px and 1280px verified same-tab entry, absence of catalogue chrome, ledger fit, return link, direct URL and reload. The later 21 November entry records the human review outcome.

Om requested an expanded catalogue and the Start Workflow button style for the clinic link. All five catalogue sections now open on load, intake autofocus is off in the catalogue, and the clinic link uses the existing outline style. Build, 17 tests and Chrome checks at 390px and 1280px passed. Om flagged the standalone ledger composition in his screenshot. Proposed revision: give /clinic a clear page header, move patient search above the table, and improve table alignment and contrast. Layout remains under review.

| Date | Event | Authorization / outcome |
| --- | --- | --- |
| 2026-11-16 | Workflow setup initialized | User approved the proposed skill plus state record. PREPARE / NOT_STARTED; no delivery slice selected or implemented. |
| 2026-11-18 | PREPARE / NOT_STARTED → PREPARE / WAITING_FOR_HUMAN | Om requested the first PREPARE session. S01 proposed, contribution reserved, selection and BUILD approval pending. |
| 2026-11-18 | PREPARE continued | Om clarified search behavior and requested a connected workflow design review. Replaced the prior approval prompt with a question about registration intent. No BUILD authorization. |
| 2026-11-18 | PREPARE continued | Om confirmed two search rules, requested durable preservation of the full review and explained the treatment default and examination-only exception. Demo scope decision pending. |
| 2026-11-18 | PREPARE continued | Om approved examination-only checkout for the demo, scheduled with checkout. Patient selection remains the first proposed implementation slice. |
| 2026-11-18 | PREPARE continued | Om proposed entry-specific destinations, a ledger success dialog and possible profile actions including standardized treatment. Recommendation pending his review: show the saved profile for general registration; use the ledger form's success state for Continue to treatment, Examination-only checkout and a quiet exit. Fee issuance and payment follow existing checkout policy. Exact presentation and profile actions remain open. |
| 2026-11-18 | PREPARE continued | Om selected the two ledger actions and deferred the treatment destination. Invoice-source design checked. Proposed a bounded search interaction build; implementation approval pending. |
| 2026-11-18 | PREPARE review | Om independently added form submit prevention in SearchInput.tsx. Source reviewed; browser behavior unverified. Remaining AI scope is the parent selection logic. Om retains the later patient-to-complaint integration. |
| 2026-11-18 | PREPARE → BUILD | Om approved the remaining fix. Production build and 17 existing tests passed. Headless Chrome exercised short input, eligible match, zero matches, explicit registration and patient selection, and changing the query after highlighting. Zero main-frame navigations during those interactions. Prototype actions still show alerts. Human practice pending. |
| 2026-11-18 | BUILD → PRACTICE | Om performed the requested walkthrough and explained the inactive index. Verification proposed. |
| 2026-11-18 | PRACTICE → VERIFY | Om approved verification. Current diff reviewed against the recorded Chrome run, production build and 17 passing tests; subsequent comment edits have no behavioral effect. Om demonstrated typing versus arrow navigation. S01 keyboard checks pass on mock data with prototype alerts. Git's default whitespace check flagged CRLF; the CRLF-aware check passed. CLOSE pending. |
| 2026-11-18 | VERIFY → CLOSE / COMPLETE | Om approved closure. The keyboard subset of P05.06 is complete on the frontend working tree based on e2c2f4d. The broader task stays open because selection still uses prototype alerts. Proposed next slice: open registration from ledger search and carry an editable name or mobile number into the form. |
| 2026-11-18 | S01 CLOSE → S02 PREPARE | Om authorized the frontend commit and next PREPARE. Commit 01a8330 contains the keyboard fix and existing Tailwind edits. Registration handoff proposed; implementation pending. |
| 2026-11-18 | S02 PREPARE → BUILD | Om approved the handoff. AI implemented the three proposed frontend files. Production build and 17 tests passed. Chrome at 390px and 1280px verified keyboard partial-phone entry, mouse name entry, editable fields, both close controls, retained query, focus return and existing-patient selection. Prototype submission still has no backend persistence. Om's practice review is pending. |
| 2026-11-18 | S02 BUILD correction | Om flagged that the clinic ledger still used the rejected layout. Implemented a constrained workspace with a page header, OPD count, and search before the table, using the existing ledger rows and search behavior. Chrome at 1366px and 390px verified the layout, keyboard and mouse selection, and catalogue round trip. Production build and 17 tests passed. |
| 2026-11-18 | S02 comparison preview | Om requested an alternate using Stageshow and UI/UX Pro Max. Added /clinic-preview on the same branch for comparison with /clinic. It uses the same ledger entries and patient search. Production build, 17 tests, and Chrome checks at 360px, 390px, 768px, and 1366px passed. Selection of a layout remains pending. |
| 2026-11-18 | S02 comparison revised | Om clarified that treatment is logged after it finishes. Updated the prototype fixtures and type to Completed (unpaid) and Paid. Replaced the preview's summary rail and table with a newest-first journal grouped by hour, using the same finished visits and search. Build, 17 tests, and Chrome at 390px and 1366px passed. |
| 2026-11-18 | S02 busy-day comparison | Om requested 60–70 entries, a Table/Timeline switch, collapsible hours, and consistent patient identities and search. Added 66 visits linked to 67 registered patients, with 19 visits at 2–3 PM and 23 multi-complaint visits. Restored the open timeline with the hour gutter and visit cards after Om rejected the inset panel. Both views share search, and patients remain searchable regardless of today's visits. Verified fixtures, build, 17 tests, and Chrome at 390px and 1366px. |
| 2026-11-18 | S02 timeline reference correction | Om supplied the previous layout and showed the gaps left by collapsed desktop hours. Restored the full-width timeline header, count placement, search width, and card gutters. Closed desktop hours now occupy compact full-width rows. Chrome at 390px, 820px, and 1366px verified open and collapsed states, preserved search, and both views. Build and 17 tests passed. |
| 2026-11-18 | S02 timeline navigation preview | Om delegated the design after reviewing the accordion research. Preserved the hour gutter and cards in a continuous timeline and reused the existing menu to jump to an hour. Chrome at 390px and 1366px verified the jump, stable page height with all 66 visits visible in the list, focus at the chosen hour, and continued access to the menu. Build and 17 tests passed. Visual review pending. |
| 2026-11-18 | S02 review packaging | Om requested a separate mock-data change and a frontend PR. Local main contains mock-data commit c41add4 above keyboard and Tailwind commit 01a8330. Isolated builds and 17 tests passed for local main and PR head 654d62c. Opened draft PR #99 on codex/clinic-ledger-workspace with three review commits above local main. Automatic approval blocked the main push because it would publish both local commits. Remote main remains e2c2f4d, so the draft currently shows five commits. |
| 2026-11-18 | S02 main published | Om approved pushing both named commits. Verified remote main at c41add4 and the live branch comparison at three commits ahead and zero behind. GitHub accepted the push and reported bypassing its pull-request and verified-signature rules. Draft PR #99 still reported its earlier base at the initial check. |
| 2026-11-21 | S02 BUILD / WAITING_FOR_HUMAN refreshed | PR #99 is merged. Om authorized the separate local intake commit `401e897`. The isolated intake build, 17 tests, lint and Chrome checks passed. The 2 PM human walkthrough and approval to enter PRACTICE are pending. |
| 2026-11-21 | S02 BUILD human review completed | Om confirmed that Timeline → Jump to hour → 2 PM works as expected and explained that his merge of PR #99 reflected that acceptance. The 18 November pending review is resolved. Approval to enter PRACTICE is pending. |
| 2026-12-16 | Documentation refresh | Om requested the demo records be refreshed and committed. Recorded current repository evidence and the later hands-on preference without advancing the workflow, approving a slice, or changing application code. |

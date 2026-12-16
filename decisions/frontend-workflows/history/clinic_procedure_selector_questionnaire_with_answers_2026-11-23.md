# Clinic Procedure Selector — Questionnaire + Answer Sheet

**Source questionnaire:** `clinic_procedure_selector_pending_decisions_review_2026-11-22.md` (22 November 2026)  
**Answer-sheet update:** 23 November 2026, based on the voice questionnaire decisions in this conversation  
**Document status:** Decision record, **not** implementation authorization. Original questionnaire and option text retained below. **Answers appended to each question supersede old recommendations, audit notes, and previous wording wherever they conflict.** No source code was changed.

## Decision status at a glance

- **38 approved answers**, **1 closed by retaining existing mockup** (Q35), and **1 not applicable** (Q14). The remaining decisions resolve Q05–Q07, Q21, Q37 and Q38.
- **Important numbering correction:** In the voice discussion the assistant incorrectly relabeled invented Undo questions as “Q37/Q38” and deferred them. The *original* Q37 (audit provenance) and Q38 (usability test) were never actually asked or approved. The invented Undo variants remain grouped with deferred Q05–Q07. There are exactly **40 original questions**, not 42.
- **Q21 counting:** Each procedure can be selected once per complaint per treatment; each completed treatment containing it contributes one occurrence.
- **Q33 revision:** The later approval of `sessionStorage` supersedes the earlier `localStorage` proposal. Day-end expiry, patient/user scoping, and logout cleanup remain requirements to implement, not proof they are already implemented.

### Quick answer register

| Question | Status | Recorded answer |
|---|---|---|
| Q01 | APPROVED — A | Replace unapplied choices with latest eligible procedures; mark Ready. |
| Q02 | APPROVED — custom confirmation | Always show affected-complaint confirmation and general discard warning. |
| Q03 | APPROVED — custom review workflow | Final Review treatment → Submit confirms care; bulk dialog only changes draft. |
| Q04 | APPROVED — updated | Reset clears all selections for affected complaints, including later edits; no prior-state restoration. |
| Q05 | APPROVED — updated | Reset clears later edits and Apply actions; previously Ready complaints remain untouched. |
| Q06 | APPROVED — updated | Reset expires after 10 seconds or final Submit. |
| Q07 | APPROVED — updated | Bulk Repeat is disabled during the 10-second Reset window and re-enabled afterward. |
| Q08 | APPROVED — updated | When none qualify, show “No eligible complaints to repeat.” |
| Q09 | APPROVED — custom partial-copy / manual-apply rule | Active subset copied as unapplied; warn about inactive procedures; affected complaints stay Needs. |
| Q10 | APPROVED — A | Same-day earlier completed treatment qualifies as repeat source. |
| Q11 | APPROVED — A, with workflow clarification | Only finalized backend treatments qualify; frontend drafts are temporary. |
| Q12 | APPROVED — updated | Repeat Previous; Repeat Previous for All; success toast offers Reset. |
| Q13 | APPROVED — updated | Counts toast with Reset for 10 seconds; no Repeated tag. |
| Q14 | SKIPPED / NOT APPLICABLE | Not applicable because Q13 removed row tags. |
| Q15 | APPROVED — A | Individual Repeat fills working selections only. |
| Q16 | APPROVED — custom replacement and cancel behavior | Replace working selection; Cancel restores previously applied state, not overwritten unapplied edits. |
| Q17 | APPROVED — B | Keep clickable action; explain ineligibility on click. |
| Q18 | APPROVED — C | Repeat on Ready can alter working selections without auto-applying. |
| Q19 | APPROVED — A | 30-day cutoff uses clinic-local calendar dates; exactly 30 qualifies. |
| Q20 | APPROVED — A | Use entire completed history for each complaint. |
| Q21 | APPROVED — updated | One occurrence per completed treatment containing the procedure; no duplicate counting or quantity logic. |
| Q22 | APPROVED — A | Tie break by recent performance, then stable name/code. |
| Q23 | APPROVED — A | No history from other complaints; use clinic-frequency fallback. |
| Q24 | APPROVED — A | Clinic-common ranking uses current branch. |
| Q25 | APPROVED — A | Full-catalog search plus Browse all. |
| Q26 | APPROVED — A | Show source labels and relevant dates. |
| Q27 | APPROVED — custom existing layout | Keep selected procedures visible beneath complaint row in left panel. |
| Q28 | APPROVED — A | Empty Save & next shows inline validation and stays put. |
| Q29 | APPROVED — A, modified | Save changes stays on Ready complaint; disable Save/hide Discard when clean. |
| Q30 | APPROVED — B | Save & next disabled when all Ready; Review action stays elsewhere. |
| Q31 | APPROVED — A | Prompt “Apply the selected procedures to continue.” |
| Q32 | APPROVED — A | Keep working selections on navigation within workflow. |
| Q33 | APPROVED — revised custom sessionStorage policy | Use sessionStorage; refresh recovery, no guaranteed reopening recovery; cleanup by user/day. |
| Q34 | APPROVED — A | Show working procedure names and Unapplied changes marker. |
| Q35 | CLOSED — preserve existing mockup | Retain existing desktop mockup highlighting; no redesign. |
| Q36 | APPROVED — A | Pin mobile header, search, and Apply/Cancel controls. |
| Q37 | APPROVED — updated | Normal audit metadata; no copy source or button provenance. |
| Q38 | APPROVED — updated | No dedicated usability study or new MVP testing requirement. |
| Q39 | APPROVED — A, as covered by Q09 | Inactive procedures unselectable; visible in historical explanation if relevant. |
| Q40 | APPROVED — updated | Aggregate counts, no skip reasons, and a temporary Reset action. |

## Additional cross-cutting decisions made during the discussion

**Backend / frontend boundary:** Until final Review treatment → Submit, selecting, applying, Repeat Previous, and Undo Repeat affect only the frontend draft. Previously submitted treatment records are the only eligible repeat source. The backend must reject inactive procedures in new submissions. Historical inactive procedures remain available as read-only context.

**Prefetching:** Upon opening a patient's treatment-recording workflow, fetch in one batched response the data needed for selected/active complaints, the most recent completed treatment per complaint, its procedures and dates, procedure active/inactive information, and history/branch-level procedure frequency summaries. Reuse this data while moving among complaints; fetch or refresh missing/stale data when complaints change. Do not assume a hard five-complaint maximum or pull every raw historic visit to compute ranking. Implementation details require codebase review.

**Bulk confirmation and post-action feedback:** Before applying, the dialog lists affected complaints, warns that unapplied working selections will be discarded, and summarizes inactive procedures across affected complaints. A successful bulk operation shows a *counts-only* toast (Q13/Q40), with no per-row Repeated tags. When nothing qualifies, show “No eligible complaints to repeat.” without a confirmation dialog (Q08). The success toast also offers Reset for 10 seconds.

**Reset semantics:** A successful bulk operation offers Reset in a 10-second toast. Reset clears all selections for affected complaints, including later edits or Apply actions, without restoring prior choices. Repeat Previous for All is disabled during that window and enabled afterward; final Submit invalidates Reset. Q09 partial-copy handling remains in force.

---

## Original questionnaire, annotated with decisions

### Original questionnaire (22 Nov 2026)

**Date:** 22 November 2026  
**Basis:** Full discussion and `clinic_procedure_selector_decision_handoff_2026-11-22.md` (the prior 312-line handoff).  
**Purpose:** Expose every material unsettled decision, including assistant-originated suggestions and details prematurely labeled ESTABLISHED. This is **not** implementation authorization or a replacement finalized handoff.

## How to answer

Reply with `Q01=A, Q02=B, ...`, or write `Q05=change: ...`. `A/B/C` are choices, **not** a poll. **Rec** marks my preferred option, **not** user approval. You may answer all in one pass. If any choice remains unanswered, it stays OPEN or PROPOSED. No default will be silently promoted to ESTABLISHED.

## Audit corrections and newly established decisions

1. **ERRONEOUS ESTABLISHED RULE — RETRACTED:** The prior handoff automatically excluded any complaint with unapplied working checkbox changes from bulk repeat. The user objected. Unapplied ≠ applied/Ready; **a complaint must not be skipped solely because its selections are unapplied.** We must decide how bulk repeat handles those work-in-progress selections (Q01–Q02). Remove the old rule from the executive register, §7 eligibility/exclusions, Example 3, §8 transition table, guardrails §9, AS-14, AS-16 and any derived counts.
2. **ESTABLISHED:** The bulk action control changes from **Repeat** to **Undo repeat** after a successful bulk application. Precise Undo semantics remain under review (Q04–Q07).
3. **ESTABLISHED:** Bulk repeat must be idempotent: no duplicate procedures or additional unintended changes merely because action is invoked repeatedly. Exact technical enforcement is an engineering detail to design, not a new product-policy decision.
4. **STILL ESTABLISHED:** Complaints whose current treatment already has **applied** procedures (Ready) are not overwritten by bulk repeat. New complaints and those with complaint-specific latest treatment older than 30 days are ineligible; complaints absent from today's selection are never added. Sources are **per complaint**, not the patient's one overall last visit.
5. **NOT APPROVED (correctly or ambiguously marked in prior handoff):** Automatic protection of every unapplied edit; individual Repeat always creating working-only rather than applied selections; specific disabled-button / eye-icon treatment; mandatory separate Browse-all action; patient-wide fallback ranking; stronger active-row treatment; sticky mobile header/footer; exact 30-day timestamp semantics; bulk attestation mechanism; Undo conflict/lifetime handling; data retention/audit mechanics; detailed user-testing gates.
6. **Previously stated as ESTABLISHED but too strong:** The prior handoff called the entire bulk eligibility list and all outcomes approved, even though the unapplied-edits exclusion was authored by the assistant. Treat scenarios relying on that exclusion as invalid until revised.

## A. Bulk repeat: source, conflicts, confirmation, Undo

**Q01. Eligible complaint has unapplied selections, no applied procedures. What should bulk Repeat do?**  
A. Replace its unapplied selections with the most recent complaint-specific procedures, then mark Ready. **[Rec, consistent with not skipping]**  
B. Merge previous procedures with its unapplied selections, then mark Ready.  
C. Keep unapplied selections unchanged and mark Ready using *only* those, without copying previous procedures (changes the meaning of Repeat).  
D. Custom rule.

> **Decision as of 23 Nov 2026 — APPROVED — A:** Replace unapplied working selections for eligible not-Ready complaints with that complaint’s latest eligible procedures; apply the copies to today’s frontend draft and mark Ready. Prior unapplied choices are discarded.

**Q02. If Q01=A or B, should the action warn that unsaved work is being replaced/merged?**  
A. No extra dialog; show result/tag and allow Undo. **[Rec for speed]**  
B. Small confirmation only when a conflict exists.  
C. Always ask before bulk repeat.

> **Decision as of 23 Nov 2026 — APPROVED — custom confirmation:** Always show the bulk confirmation dialog listing affected complaints, plus a general warning that unapplied selections will be discarded. Do not identify which particular complaints have unapplied edits. Provide Confirm/Cancel.

**Q03. What constitutes verification that copied procedures were actually performed *today*?**  
A. A clearly labeled deliberate bulk click itself is staff confirmation; apply eligible copies directly to draft as Ready. **[Rec for requested single-action workflow]**  
B. Small one-step confirmation stating that the copied procedures were performed today.  
C. Populate as unapplied; staff individually apply them later.  
**Important:** Historical records alone must never be treated as evidence of today's care.

> **Decision as of 23 Nov 2026 — APPROVED — custom review workflow:** Bulk confirmation updates only the frontend treatment draft. The existing Review treatment screen presents all selected procedures, whether copied or manually selected; final Submit is the staff confirmation and the point of backend submission. No separate attestation inside the bulk dialog.

**Q04. When Undo repeat is clicked, what should it restore?**  
A. Exact state just before that bulk operation for **affected complaints only**, including earlier unapplied checkbox selections; never touch unaffected complaints. **[Rec]**  
B. Simply clear everything copied in the operation, even if a complaint had earlier unapplied choices.  
C. Other.

> **Decision as of 23 Nov 2026 — APPROVED — revised Reset:** Reset clears all procedure selections for complaints affected by the bulk operation, including subsequent edits and Apply actions, returning them to Needs a procedure. It does not restore previous unapplied choices or touch complaints already Ready before the operation. No previous-state snapshots are required; the frontend tracks affected complaint IDs. Q09 remains the exception for inactive-procedure partial copies.

**Q05. Someone edits one of the repeated complaints *after* bulk apply, then clicks Undo.**  
A. Undo only untouched repeated complaints; preserve later edited ones and report partial Undo. **[Rec]**  
B. Disable Undo whenever any affected repeated complaint has been edited; explain.  
C. Confirm before reverting later manual edits.

> **Decision as of 23 Nov 2026 — APPROVED — custom Reset:** Reset clears all selections for affected complaints, including subsequent edits and Apply actions within the 10-second window. Complaints already Ready before bulk Repeat remain untouched. No edit tracking or previous-state snapshots are required; the frontend tracks affected complaint IDs.

**Q06. How long does the Repeat → Undo state persist?**  
A. Until navigating away from the procedure page (clearly visible only in that session).  
B. Throughout the editable visit draft, including returning to the page/refresh; unavailable after final treatment submission. **[Rec, if feasible]**  
C. Until the next manual edit to any affected complaint.

> **Decision as of 23 Nov 2026 — APPROVED — 10 seconds:** Offer Reset in the toast for 10 seconds. It expires automatically; final Submit invalidates it immediately. Manual edits do not invalidate it.

**Q07. What if additional complaints become eligible *after* the first bulk application while the button displays Undo?**  
A. Keep Undo for that operation; new complaints use individual Repeat or manual selection until Undo/refresh.  
B. Support an additional bulk repeat after Undo is resolved; separate action available if needed. **[Rec for functionality; UI can stay simple]**  
C. Recompute and run Repeat again despite displaying Undo (not recommended: label/action mismatch).

> **Decision as of 23 Nov 2026 — APPROVED — cooldown:** Disable Repeat Previous for All during the 10-second Reset window, then re-enable it regardless of whether new complaints were added. If eligible complaints exist, use the normal confirmation and Repeat workflow; otherwise show “No eligible complaints to repeat.” Already Ready complaints remain unaffected.

**Q08. Bulk Repeat finds zero eligible complaints.**  
A. Keep button clickable; explain "Nothing to repeat" with concise reasons. **[Rec]**  
B. Disable it with visible explanatory text.  
C. Hide it until at least one complaint is eligible.

> **Decision as of 23 Nov 2026 — APPROVED — updated wording:** When bulk Repeat is available, keep it clickable even if no complaints qualify; show “No eligible complaints to repeat.” without confirmation or draft changes. It is disabled during the Q07 Reset window.

**Q09. A procedure in the latest treatment is no longer in the active catalog.**  
A. Skip the **entire complaint** in bulk; explain it needs manual review. **[Rec for record integrity]**  
B. Copy the remaining valid procedures and mark Ready, explicitly disclose omissions.  
C. Permit copying inactive IDs (not recommended).

> **Decision as of 23 Nov 2026 — APPROVED — custom partial-copy / manual-apply rule:** If latest treatment includes inactive procedures, copy only active procedures as unapplied working selections; keep that complaint under Needs until staff manually reviews/applies. Fully valid complaints can become Ready normally. Bulk dialog must warn, e.g. “1 unavailable procedure affects 4 complaints.” Backend provides historical inactive IDs/status for context but rejects them for any new treatment. If no active procedure remains, there is nothing to populate and the complaint stays Needs (edge behavior noted for engineering verification).

**Q10. The latest treatment was already performed earlier on the same calendar date (morning session; new evening session).**  
A. Allow as source, provided it is a distinct completed treatment for that complaint. **[Rec]**  
B. Only allow source from a preceding calendar date.  
C. Other.

> **Decision as of 23 Nov 2026 — APPROVED — A:** A completed treatment from an earlier session on the same calendar date is eligible for Repeat for a distinct new session of the same complaint.

**Q11. What must count as a completed treatment usable as a repeat source?**  
A. A finalized treatment/visit record, excluding voided/cancelled/uncommitted drafts. **[Rec]**  
B. Any saved draft with at least one procedure.  
C. Other; define completion against the clinic's actual status model.

> **Decision as of 23 Nov 2026 — APPROVED — A, with workflow clarification:** Only previously finalized/submitted treatments from backend history can be Repeat sources. Save & next and Ready are frontend-draft operations, not backend submissions. Unsubmitted drafts are not historical treatment and expire at the treatment-day boundary.

**Q12. Final text of the bulk button (it repeats each complaint's latest *eligible* treatment, not a single visit).**  
A. `Repeat recent procedures` **[Rec]**  
B. `Repeat last treatment`  
C. `Repeat previous procedures`  
D. `Repeat last visit`  
E. Your wording. All successful versions transition to `Undo repeat`.

> **Decision as of 23 Nov 2026 — APPROVED — revised custom labels:** Individual button: “Repeat Previous”. Bulk action: “Repeat Previous for All”. A successful bulk action offers “Reset” in a 10-second toast; the bulk button is temporarily disabled rather than changing to Undo. The confirmation dialog explains affected complaints and relevant warnings.

**Q13. What feedback after bulk Repeat?**  
A. Brief toast/banner with changed count and skipped-reason counts, plus `Repeated` tag on affected rows. **[Near-established from your proposal; verify exact combination]**  
B. Only toast/banner, no row tags.  
C. Only inline row tags, no toast/banner.

> **Decision as of 23 Nov 2026 — APPROVED — updated:** After bulk Repeat, show an aggregate-count toast with a 10-second Reset action; do not add Repeated row tags. Q40 governs the counts.

**Q14. When should the `Repeated` tag disappear?**  
A. After individual manual modification of that complaint's procedures (provenance no longer fully describes current selection); after Undo also remove. **[Rec]**  
B. Retain while any originally copied procedure remains, even after changes.  
C. Retain until final treatment review, regardless of edits.

> **Decision as of 23 Nov 2026 — SKIPPED / NOT APPLICABLE:** No Repeated row tag exists under Q13, so its disappearance is not a decision to make.

## B. Individual complaint Repeat

**Q15. For an eligible complaint, what does its individual `Repeat` action do?**  
A. Populate *working/unapplied* selections; Save & next / mobile Apply is needed for Ready. **[Previously assistant-stated as established; needs your explicit decision]**  
B. Immediately apply to today's draft and mark Ready, like bulk Repeat.  
C. Other.

> **Decision as of 23 Nov 2026 — APPROVED — A:** Individual Repeat Previous populates only the working/unapplied checkboxes. Staff must explicitly Save & next / Apply to mark the complaint Ready.

**Q16. If an individual complaint already has unapplied selections, pressing its Repeat action should:**  
A. Replace the working selections with the complaint's last eligible treatment. **[Rec]**  
B. Merge the two sets.  
C. Ask Replace / Merge / Cancel, only for this complaint.  
D. Do nothing and explain why.

> **Decision as of 23 Nov 2026 — APPROVED — custom replacement and cancel behavior:** Individual Repeat Previous replaces current working choices. If previous choices had been applied/saved to the frontend draft, Cancel restores those applied choices. If choices were only unapplied, the prior working choices are discarded; Cancel does not recover them. No backend mutation occurs before final submission.

**Q17. How should ineligible individual Repeat be presented?**  
A. Visible disabled `Repeat unavailable` action with immediate explanatory text (stale, new, no valid procedures). **[Rec]**  
B. Normal Repeat action opens an explanation when clicked.  
C. Replace with info icon explaining why it is unavailable.  
D. Hide action and display a one-line reason instead.

> **Decision as of 23 Nov 2026 — APPROVED — B:** Individual “Repeat Previous” button remains visible and clickable even when unavailable; clicking shows the reason, e.g. no history or outside the 30-day window.

**Q18. If a complaint is already Ready, should individual Repeat still be actionable?**  
A. No; show recorded procedures and permit manual corrections, but never overwrite by Repeat. **[Rec]**  
B. Yes, but only after explicit replace confirmation.  
C. Yes, fill working selection without applying (needs separate save).

> **Decision as of 23 Nov 2026 — APPROVED — C:** On an already-Ready complaint, individual Repeat Previous may replace the working selections, but does not change the applied Ready selection until staff explicitly saves/applies.

## C. Ranked procedure picker

**Q19. How should we interpret "within 30 days"?**  
A. Compare clinic-local **calendar dates**; exactly 30 dates ago qualifies; 31 does not. **[Rec for receptionist-facing clarity]**  
B. Exact elapsed 30×24 hours; exactly 720 hours qualifies.  
C. A configurable clinic rule, no fixed convention yet.

> **Decision as of 23 Nov 2026 — APPROVED — A:** Compare clinic-local calendar dates: exactly 30 days ago qualifies; 31 days ago does not.

**Q20. For complaints whose last treatment is >30 days old, historical procedure frequency should cover:**  
A. All completed treatments for that complaint. **[Simple starting point; Rec]**  
B. Only the last 90 days.  
C. Last N treatments (state N).  
D. Weighted recency + frequency (requires explicit formula).

> **Decision as of 23 Nov 2026 — APPROVED — A:** Historical frequency for a stale complaint uses the complaint’s entire completed treatment history.

**Q21. How is a procedure's historical frequency counted?**  
A. Number of distinct completed treatment occurrences for that complaint containing it. **[Rec]**  
B. Raw procedure rows (might overcount duplicates).  
C. Other.

> **Decision as of 23 Nov 2026 — APPROVED — one occurrence per completed treatment:** Each procedure may be selected only once per complaint within a treatment. Each completed treatment containing it contributes one occurrence; five completed treatments containing IFT count as five. No duplicate procedure counting or quantity logic.

**Q22. When two historical procedures have equal frequency, sort by:**  
A. Most recently performed, then name/code for stability. **[Rec]**  
B. Alphabetical only.  
C. Clinic popularity.

> **Decision as of 23 Nov 2026 — APPROVED — A:** When frequency ties, sort by most recently performed, then stable alphabetical name/code ordering.

**Q23. After same-complaint history cannot fill the initial four, should treatments from a patient's *other complaints* influence this complaint's suggestions?**  
A. No; go directly to clinic-frequency suggestions. **[Rec: avoids anatomically irrelevant suggestions]**  
B. Yes, patient-wide recent/historical procedures before clinic-wide fallback.  
C. Use only other complaints for the same body region.

> **Decision as of 23 Nov 2026 — APPROVED — A:** Do not use the patient’s other complaints as a fallback. After same-complaint history, use clinic-frequency suggestions.

**Q24. What is "clinic common procedure"?**  
A. Frequency at the current branch. **[Rec for immediate local relevance]**  
B. Frequency across all branches under the clinic owner.  
C. A manually curated clinic-wide ordering, not calculated usage.

> **Decision as of 23 Nov 2026 — APPROVED — A:** “Clinic common” means most frequently performed at the current branch.

**Q25. How should users reach valid procedures outside the visible top four (or >4 recency group)?**  
A. Search entire catalog + a lightweight `Browse all` option. **[Rec: supports recognition and search]**  
B. Search entire catalog only.  
C. Show the entire checklist beneath recommendations by default.

> **Decision as of 23 Nov 2026 — APPROVED — A:** Full active-catalog search plus a lightweight Browse all action.

**Q26. Should the UI show source context for suggestions?**  
A. Show `Last treated [date]` and concise source labels (`Last treatment`, `Previously used`, `Clinic common`) without extra rows. **[Rec]**  
B. Only show source/date on demand.  
C. No labels or dates; just ordered checkboxes.

> **Decision as of 23 Nov 2026 — APPROVED — A:** Show relevant last-treatment dates and concise source labels such as Last treatment, Previously used, Clinic common.

**Q27. If a checked procedure is no longer in the default top suggestions after switching/searching, should it still be easy to see?**  
A. Keep selected procedures visible together at top or in a compact selected summary. **[Rec]**  
B. Keep fixed ranked order and depend on search/list navigation.  
C. Other.

> **Decision as of 23 Nov 2026 — APPROVED — custom existing layout:** Keep selections in their complaint-specific working/applied state and display selected procedure names under the corresponding complaint row in the left panel, even if no longer visible among right-panel suggestions. No separate selected-summary widget was requested.

## D. Desktop/mobile save and validation state

**Q28. Desktop Save & next with zero checked procedures:**  
A. Do not save as Ready; show inline validation on active complaint and remain. **[Rec]**  
B. Move focus to next pending complaint without applying; current stays Needs.  
C. Other.

> **Decision as of 23 Nov 2026 — APPROVED — A:** On a Needs complaint, Save & next with zero selected shows inline validation and does not mark Ready or advance.

**Q29. On a Ready complaint, when working edits are committed:**  
A. Use `Save changes` label, keep current complaint active; if last procedure removed, move to Needs. **[Rec]**  
B. Reuse `Save & next` and automatically select next Needs complaint.  
C. Other.

> **Decision as of 23 Nov 2026 — APPROVED — A, modified:** For a Ready complaint use Save changes, remain on that complaint, and return it to Needs if the final applied procedure is removed. When no unsaved changes remain, Save changes is disabled and Discard disappears; both become available with new edits.

**Q30. When last pending complaint is successfully saved:**  
A. Right-panel primary button becomes `Review treatment`. **[Rec]**  
B. Stay on finished complaint and retain Save & next disabled.  
C. Explicit `All complaints recorded` completion message with separate Review CTA.

> **Decision as of 23 Nov 2026 — APPROVED — B:** When no pending complaints remain, keep Save & next disabled. The existing Review treatment action remains available elsewhere; do not automatically replace the right-panel button.

**Q31. If Review treatment is clicked while a complaint has unapplied procedures:**  
A. Focus it and say `Apply the selected procedures to continue` instead of `Select a procedure`. **[Rec]**  
B. Ignore its unapplied selections and use generic missing-procedure message.  
C. Automatically apply them when Review is clicked (contradicts explicit apply principle).

> **Decision as of 23 Nov 2026 — APPROVED — A:** If Review treatment encounters checked but unapplied selections, focus that complaint and display “Apply the selected procedures to continue.”

**Q32. What happens to unapplied desktop checkbox selections on Back/navigation away?**  
A. Retain working selections in today's draft and restore on return; they stay Needs until applied. **[Rec if persistence is feasible]**  
B. Warn and discard unless the user applies them.  
C. Discard silently (not recommended).

> **Decision as of 23 Nov 2026 — APPROVED — A:** Within the same treatment workflow, navigating away and returning retains working/unapplied and applied selections; working choices do not become Ready automatically.

**Q33. What about a page refresh or reopened visit after browser restart?**  
A. Retain only applied draft procedures; unapplied working edits are ephemeral, but warn when possible. **[Rec for MVP complexity]**  
B. Persist unapplied selections as well, distinctly flagged and never Ready.  
C. Restore them only inside the same browser session.

> **Decision as of 23 Nov 2026 — APPROVED — revised custom sessionStorage policy:** Use sessionStorage for the frontend-only draft: preserve it across refresh and same-tab navigation, but do not promise recovery after tab/browser closure. Scope to the authenticated user and patient, clear on logout, and invalidate at treatment-day rollover. This supersedes the earlier localStorage approval; browser session-restore behavior may vary.

**Q34. How should an unapplied complaint row display procedure names?**  
A. Show working procedures labeled `Unapplied changes`; leave readiness as Needs. **[Rec]**  
B. Only show applied procedure names; show the `Unapplied changes` marker without names.  
C. Display both Applied and Working in separate lines.

> **Decision as of 23 Nov 2026 — APPROVED — A:** Display working procedure names under their complaint row with an Unapplied changes indicator, leaving readiness determined by applied selections.

**Q35. Desktop active complaint visual cue:**  
A. Strong selected-row highlight + clear right-panel `Recording for [complaint]` heading. **[Rec]**  
B. Existing modest highlight and changing title are sufficient.  
C. Make right-panel editing modal (would abandon agreed split workflow).

> **Decision as of 23 Nov 2026 — CLOSED — preserve existing mockup:** Keep the existing desktop active-complaint highlight from the previously shown mockups. No additional redesign or newly mandated “Recording for…” heading was approved.

**Q36. Mobile picker mechanics:**  
A. Sticky complaint header/search and sticky Apply/Cancel footer, only checklist scrolls. **[Rec]**  
B. Existing mobile screenshot's scrolling behavior unchanged until testing reveals a problem.  
C. Other.

> **Decision as of 23 Nov 2026 — APPROVED — A:** On mobile, keep complaint header, search, and Apply/Cancel controls pinned while the procedure checklist scrolls.

## E. Data integrity and rollout (recommendations not previously approved)

**Q37. Should bulk copies retain a provenance/audit link (actor, time, source treatment, affected complaint) in the application record?**  
A. Yes, beyond visible `Repeated` UI tag. **[Rec for clinical accountability and undo]**  
B. Only record normal updated-by/updated-at; no source-treatment trace.  
C. Keep source metadata in draft only, not permanent record.

> **Decision as of 23 Nov 2026 — APPROVED — B:** Repeat Previous is a frontend convenience. The backend stores finalized treatment procedures and normal audit metadata, but no copied-from treatment or button provenance, and no additional provenance tables or fields.

**Q38. Is a pre-implementation staff usability comparison required for procedure ranking?**  
A. Test the long list against ranked shortlist with 5–8 realistic complaint scenarios, using at least one real receptionist; compare errors and time. **[Rec]**  
B. Implement based on established rules and run observational validation after release.  
C. No dedicated test for initial release.

> **Decision as of 23 Nov 2026 — APPROVED — C:** No dedicated pre-implementation usability study or new MVP testing requirement. The approved ranking uses completed treatment history; no manual ranking adjustments or additional features are required.

**Q39. If a procedure suggestion or copied record is invalid/unavailable, what's the fallback in the *manual picker*?**  
A. Don't let it be selected; explain its historical presence if relevant, retain full search of valid catalog. **[Rec]**  
B. Hide it entirely, with no explanation.  
C. Allow selecting deprecated procedures.

> **Decision as of 23 Nov 2026 — APPROVED — A, as covered by Q09:** Inactive/invalid procedures must not be selectable for new treatment. They may be visible, clearly disabled and identified as unavailable when explaining historical sources; searchable choices in the normal picker must be active catalog procedures only.

**Q40. How granular should bulk skipped-reason feedback be?**  
A. One count summary and per-row reason only where helpful (e.g., `42 days old`, `No previous treatment`). **[Rec]**  
B. Show only aggregate counts; staff infer individual reasons.  
C. Small detail popover with names and reasons, only when clicked.

> **Decision as of 23 Nov 2026 — APPROVED — updated:** After a successful bulk action, show aggregate copied/affected and skipped counts without individual skip reasons, and offer Reset in the toast for 10 seconds. The confirmation dialog explains affected complaints and unavailable-procedure warnings.

---

## Unchanged established baseline (not re-asked)

- Layout 1 grouped queue; desktop left complaints + right procedure picker; mobile complaint list + focused overlay; entire row clickable.
- Needs first, Ready second; no default tabs, collapsible groups or ledger layout.
- Manual performance recording required for every selected complaint; one or more applied catalog procedures for Ready; no arbitrary five-complaint maximum.
- On desktop, checkbox changes are unapplied until explicit save; switching complaints retains temporary choices, does not regroup; show an `Unapplied changes` indicator. Save & next advances without pointer movement back to left queue.
- Mobile Apply commits, Cancel/X discards local overlay edits, returns to list position.
- Review treatment remains clickable and routes to missing/incomplete complaint; cannot finish review with incomplete complaints.
- Recent same-complaint latest treatment is initial ranking priority; show all of its procedures even if five or more, otherwise fill to four via complaint history then clinic common; after >30 days rank by complaint-specific historical frequency. Search entire active catalog; never auto-check recommendations.
- For repeat, use each complaint's own latest completed treatment, including alternating visits/sessions. New and >30-day-old complaints are ineligible; never add complaints missing from today's selection; never overwrite already-Ready treatment records.
- Bulk applies fully valid eligible copies as Ready; Q09 partial copies remain unapplied under Needs a procedure. A 10-second success toast offers Reset; the bulk button is disabled during that window. Idempotency is required; no dense conflict table.

## Original next-step instruction (historical)

Produce a corrected, versioned decision handoff with a full change log. Turn only user-approved choices into ESTABLISHED rules, keep any unanswered items OPEN, remove the erroneous "skip unapplied" rule and revise all affected examples/acceptance scenarios. Do not modify source code or UI without separate instruction.


---

## Questionnaire completion and incorporation status

All 40 original questions are answered, closed, or not applicable. Q14 is not applicable; Q35 is closed by retaining the existing mockup. The 23 November decisions resolve the previously deferred Q05–Q07, the Q21 counting detail, and original Q37–Q38.

This answer sheet does not itself update the separate procedure-selector workflow record. Reconcile superseded wording there when requested. Preserve Q09: historical inactive procedures produce an unapplied partial copy for manual review rather than automatic Ready status.

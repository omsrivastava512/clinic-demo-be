# Clinic Procedure Selector — Decision Audit & One-Sitting Approval Questionnaire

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

**Q02. If Q01=A or B, should the action warn that unsaved work is being replaced/merged?**  
A. No extra dialog; show result/tag and allow Undo. **[Rec for speed]**  
B. Small confirmation only when a conflict exists.  
C. Always ask before bulk repeat.

**Q03. What constitutes verification that copied procedures were actually performed *today*?**  
A. A clearly labeled deliberate bulk click itself is staff confirmation; apply eligible copies directly to draft as Ready. **[Rec for requested single-action workflow]**  
B. Small one-step confirmation stating that the copied procedures were performed today.  
C. Populate as unapplied; staff individually apply them later.  
**Important:** Historical records alone must never be treated as evidence of today's care.

**Q04. When Undo repeat is clicked, what should it restore?**  
A. Exact state just before that bulk operation for **affected complaints only**, including earlier unapplied checkbox selections; never touch unaffected complaints. **[Rec]**  
B. Simply clear everything copied in the operation, even if a complaint had earlier unapplied choices.  
C. Other.

**Q05. Someone edits one of the repeated complaints *after* bulk apply, then clicks Undo.**  
A. Undo only untouched repeated complaints; preserve later edited ones and report partial Undo. **[Rec]**  
B. Disable Undo whenever any affected repeated complaint has been edited; explain.  
C. Confirm before reverting later manual edits.

**Q06. How long does the Repeat → Undo state persist?**  
A. Until navigating away from the procedure page (clearly visible only in that session).  
B. Throughout the editable visit draft, including returning to the page/refresh; unavailable after final treatment submission. **[Rec, if feasible]**  
C. Until the next manual edit to any affected complaint.

**Q07. What if additional complaints become eligible *after* the first bulk application while the button displays Undo?**  
A. Keep Undo for that operation; new complaints use individual Repeat or manual selection until Undo/refresh.  
B. Support an additional bulk repeat after Undo is resolved; separate action available if needed. **[Rec for functionality; UI can stay simple]**  
C. Recompute and run Repeat again despite displaying Undo (not recommended: label/action mismatch).

**Q08. Bulk Repeat finds zero eligible complaints.**  
A. Keep button clickable; explain "Nothing to repeat" with concise reasons. **[Rec]**  
B. Disable it with visible explanatory text.  
C. Hide it until at least one complaint is eligible.

**Q09. A procedure in the latest treatment is no longer in the active catalog.**  
A. Skip the **entire complaint** in bulk; explain it needs manual review. **[Rec for record integrity]**  
B. Copy the remaining valid procedures and mark Ready, explicitly disclose omissions.  
C. Permit copying inactive IDs (not recommended).

**Q10. The latest treatment was already performed earlier on the same calendar date (morning session; new evening session).**  
A. Allow as source, provided it is a distinct completed treatment for that complaint. **[Rec]**  
B. Only allow source from a preceding calendar date.  
C. Other.

**Q11. What must count as a completed treatment usable as a repeat source?**  
A. A finalized treatment/visit record, excluding voided/cancelled/uncommitted drafts. **[Rec]**  
B. Any saved draft with at least one procedure.  
C. Other; define completion against the clinic's actual status model.

**Q12. Final text of the bulk button (it repeats each complaint's latest *eligible* treatment, not a single visit).**  
A. `Repeat recent procedures` **[Rec]**  
B. `Repeat last treatment`  
C. `Repeat previous procedures`  
D. `Repeat last visit`  
E. Your wording. All successful versions transition to `Undo repeat`.

**Q13. What feedback after bulk Repeat?**  
A. Brief toast/banner with changed count and skipped-reason counts, plus `Repeated` tag on affected rows. **[Near-established from your proposal; verify exact combination]**  
B. Only toast/banner, no row tags.  
C. Only inline row tags, no toast/banner.

**Q14. When should the `Repeated` tag disappear?**  
A. After individual manual modification of that complaint's procedures (provenance no longer fully describes current selection); after Undo also remove. **[Rec]**  
B. Retain while any originally copied procedure remains, even after changes.  
C. Retain until final treatment review, regardless of edits.

## B. Individual complaint Repeat

**Q15. For an eligible complaint, what does its individual `Repeat` action do?**  
A. Populate *working/unapplied* selections; Save & next / mobile Apply is needed for Ready. **[Previously assistant-stated as established; needs your explicit decision]**  
B. Immediately apply to today's draft and mark Ready, like bulk Repeat.  
C. Other.

**Q16. If an individual complaint already has unapplied selections, pressing its Repeat action should:**  
A. Replace the working selections with the complaint's last eligible treatment. **[Rec]**  
B. Merge the two sets.  
C. Ask Replace / Merge / Cancel, only for this complaint.  
D. Do nothing and explain why.

**Q17. How should ineligible individual Repeat be presented?**  
A. Visible disabled `Repeat unavailable` action with immediate explanatory text (stale, new, no valid procedures). **[Rec]**  
B. Normal Repeat action opens an explanation when clicked.  
C. Replace with info icon explaining why it is unavailable.  
D. Hide action and display a one-line reason instead.

**Q18. If a complaint is already Ready, should individual Repeat still be actionable?**  
A. No; show recorded procedures and permit manual corrections, but never overwrite by Repeat. **[Rec]**  
B. Yes, but only after explicit replace confirmation.  
C. Yes, fill working selection without applying (needs separate save).

## C. Ranked procedure picker

**Q19. How should we interpret "within 30 days"?**  
A. Compare clinic-local **calendar dates**; exactly 30 dates ago qualifies; 31 does not. **[Rec for receptionist-facing clarity]**  
B. Exact elapsed 30×24 hours; exactly 720 hours qualifies.  
C. A configurable clinic rule, no fixed convention yet.

**Q20. For complaints whose last treatment is >30 days old, historical procedure frequency should cover:**  
A. All completed treatments for that complaint. **[Simple starting point; Rec]**  
B. Only the last 90 days.  
C. Last N treatments (state N).  
D. Weighted recency + frequency (requires explicit formula).

**Q21. How is a procedure's historical frequency counted?**  
A. Number of distinct completed treatment occurrences for that complaint containing it. **[Rec]**  
B. Raw procedure rows (might overcount duplicates).  
C. Other.

**Q22. When two historical procedures have equal frequency, sort by:**  
A. Most recently performed, then name/code for stability. **[Rec]**  
B. Alphabetical only.  
C. Clinic popularity.

**Q23. After same-complaint history cannot fill the initial four, should treatments from a patient's *other complaints* influence this complaint's suggestions?**  
A. No; go directly to clinic-frequency suggestions. **[Rec: avoids anatomically irrelevant suggestions]**  
B. Yes, patient-wide recent/historical procedures before clinic-wide fallback.  
C. Use only other complaints for the same body region.

**Q24. What is "clinic common procedure"?**  
A. Frequency at the current branch. **[Rec for immediate local relevance]**  
B. Frequency across all branches under the clinic owner.  
C. A manually curated clinic-wide ordering, not calculated usage.

**Q25. How should users reach valid procedures outside the visible top four (or >4 recency group)?**  
A. Search entire catalog + a lightweight `Browse all` option. **[Rec: supports recognition and search]**  
B. Search entire catalog only.  
C. Show the entire checklist beneath recommendations by default.

**Q26. Should the UI show source context for suggestions?**  
A. Show `Last treated [date]` and concise source labels (`Last treatment`, `Previously used`, `Clinic common`) without extra rows. **[Rec]**  
B. Only show source/date on demand.  
C. No labels or dates; just ordered checkboxes.

**Q27. If a checked procedure is no longer in the default top suggestions after switching/searching, should it still be easy to see?**  
A. Keep selected procedures visible together at top or in a compact selected summary. **[Rec]**  
B. Keep fixed ranked order and depend on search/list navigation.  
C. Other.

## D. Desktop/mobile save and validation state

**Q28. Desktop Save & next with zero checked procedures:**  
A. Do not save as Ready; show inline validation on active complaint and remain. **[Rec]**  
B. Move focus to next pending complaint without applying; current stays Needs.  
C. Other.

**Q29. On a Ready complaint, when working edits are committed:**  
A. Use `Save changes` label, keep current complaint active; if last procedure removed, move to Needs. **[Rec]**  
B. Reuse `Save & next` and automatically select next Needs complaint.  
C. Other.

**Q30. When last pending complaint is successfully saved:**  
A. Right-panel primary button becomes `Review treatment`. **[Rec]**  
B. Stay on finished complaint and retain Save & next disabled.  
C. Explicit `All complaints recorded` completion message with separate Review CTA.

**Q31. If Review treatment is clicked while a complaint has unapplied procedures:**  
A. Focus it and say `Apply the selected procedures to continue` instead of `Select a procedure`. **[Rec]**  
B. Ignore its unapplied selections and use generic missing-procedure message.  
C. Automatically apply them when Review is clicked (contradicts explicit apply principle).

**Q32. What happens to unapplied desktop checkbox selections on Back/navigation away?**  
A. Retain working selections in today's draft and restore on return; they stay Needs until applied. **[Rec if persistence is feasible]**  
B. Warn and discard unless the user applies them.  
C. Discard silently (not recommended).

**Q33. What about a page refresh or reopened visit after browser restart?**  
A. Retain only applied draft procedures; unapplied working edits are ephemeral, but warn when possible. **[Rec for MVP complexity]**  
B. Persist unapplied selections as well, distinctly flagged and never Ready.  
C. Restore them only inside the same browser session.

**Q34. How should an unapplied complaint row display procedure names?**  
A. Show working procedures labeled `Unapplied changes`; leave readiness as Needs. **[Rec]**  
B. Only show applied procedure names; show the `Unapplied changes` marker without names.  
C. Display both Applied and Working in separate lines.

**Q35. Desktop active complaint visual cue:**  
A. Strong selected-row highlight + clear right-panel `Recording for [complaint]` heading. **[Rec]**  
B. Existing modest highlight and changing title are sufficient.  
C. Make right-panel editing modal (would abandon agreed split workflow).

**Q36. Mobile picker mechanics:**  
A. Sticky complaint header/search and sticky Apply/Cancel footer, only checklist scrolls. **[Rec]**  
B. Existing mobile screenshot's scrolling behavior unchanged until testing reveals a problem.  
C. Other.

## E. Data integrity and rollout (recommendations not previously approved)

**Q37. Should bulk copies retain a provenance/audit link (actor, time, source treatment, affected complaint) in the application record?**  
A. Yes, beyond visible `Repeated` UI tag. **[Rec for clinical accountability and undo]**  
B. Only record normal updated-by/updated-at; no source-treatment trace.  
C. Keep source metadata in draft only, not permanent record.

**Q38. Is a pre-implementation staff usability comparison required for procedure ranking?**  
A. Test the long list against ranked shortlist with 5–8 realistic complaint scenarios, using at least one real receptionist; compare errors and time. **[Rec]**  
B. Implement based on established rules and run observational validation after release.  
C. No dedicated test for initial release.

**Q39. If a procedure suggestion or copied record is invalid/unavailable, what's the fallback in the *manual picker*?**  
A. Don't let it be selected; explain its historical presence if relevant, retain full search of valid catalog. **[Rec]**  
B. Hide it entirely, with no explanation.  
C. Allow selecting deprecated procedures.

**Q40. How granular should bulk skipped-reason feedback be?**  
A. One count summary and per-row reason only where helpful (e.g., `42 days old`, `No previous treatment`). **[Rec]**  
B. Show only aggregate counts; staff infer individual reasons.  
C. Small detail popover with names and reasons, only when clicked.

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
- Bulk applies eligible copies as Ready and shows lightweight outcome feedback; no dense conflict table. Newly confirmed UI behavior: Repeat button becomes Undo after a successful operation. Idempotency is required.

## After you answer

Produce a corrected, versioned decision handoff with a full change log. Turn only user-approved choices into ESTABLISHED rules, keep any unanswered items OPEN, remove the erroneous "skip unapplied" rule and revise all affected examples/acceptance scenarios. Do not modify source code or UI without separate instruction.

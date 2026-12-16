# Procedure selector and repeat-procedure workflow

**Current workflow decision record:** 23 November 2026. This record consolidates the [original handoff](history/clinic_procedure_selector_decision_handoff_2026-11-22.md), the [pending-decisions review](history/clinic_procedure_selector_pending_decisions_review_2026-11-22.md), and the later [answered questionnaire](history/clinic_procedure_selector_questionnaire_with_answers_2026-11-23.md). Later answers and subsequent clarifications supersede the original handoff where they differ. Source documents preserve their original wording, including superseded options and historical instructions.

These are workflow decisions, not evidence of implemented behavior or authorization to implement. The comparison with [Module 2 clinical records](../../study/module_2/decisions/clinical-records.md) and its [unresolved register](../../study/module_2/decisions/UNRESOLVED_AND_AUDIT_REGISTER.md), including complaint-deselection cleanup A13, has not been completed. Do not treat this document as a completed reconciliation of clinical or business records.

## Purpose and scope

Staff record procedures actually performed for each complaint selected for today's treatment. Each selected complaint needs at least one applied, active-catalog procedure before treatment review can proceed. A complaint is a distinct patient complaint record, not merely a diagnosis label; the latest treatment of that complaint may be different from the patient's latest overall visit. There is no approved five-complaint or five-procedure limit.

Suggestions are not checked automatically. Repeating is a shortcut for recording today's care, not proof that past care was performed today. The final Review treatment and Submit step confirms the recorded care; historical invoices, payments, fees, packages, charges, and complaints are not copied.

## Layout and draft state

- **Desktop:** Use a grouped complaint queue on the left and the active complaint's procedure picker on the right. Separate searches locate complaints and procedures. The entire complaint row opens its picker. Distinguish the active row with a restrained muted background and subtle border, as in the selected prototype; retain a visible keyboard-focus indication. No additional “Recording for…” heading is required.
- **Mobile:** Show the grouped list; tapping a complaint opens a picker overlay. Keep the complaint header, search, and Apply/Cancel controls pinned while the checklist scrolls. Apply commits the overlay selections to the frontend draft; Cancel or X discards edits from that opening and restores the applied selection. Return to the list's scroll context.
- **Groups:** **Needs a procedure** comes first for complaints with no applied procedure; **Ready** follows for complaints with at least one. Do not use default status tabs, collapsible groups, or a ledger layout. Rows display complaint identity, location/side, treatment type, and procedure names, without an arbitrary preview-line cap.
- **Working versus applied:** Desktop checkbox changes are working selections until saved. Switching complaints retains those selections, shows an **Unapplied changes** indicator, and does not implicitly save or move the complaint. Show working procedure names under the complaint row even when absent from the visible suggestions. Readiness always follows the applied selection; a Ready complaint with unsaved edits remains Ready until those edits are applied.
- **Save:** For a Needs complaint, **Save & next** applies a nonempty selection and focuses the next pending complaint. An empty selection produces inline validation and stays on the complaint. For an already Ready complaint use **Save changes**, remain on it, and move it to Needs a procedure if the last applied procedure is removed. When there are no unsaved changes, disable Save changes and hide Discard. When no complaints remain pending, Save & next is disabled; the separate Review treatment action remains available in the screen footer. The prototype places Back to complaints and Review treatment in that footer.
- **Review:** Review treatment stays clickable. If a complaint is incomplete, focus the first incomplete complaint and explain what is needed; if it has checked but unapplied choices, say to apply them. Do not advance to review with an incomplete complaint. A complaint not treated today should be removed from today's selection rather than assigned a fictitious procedure.

Within the same treatment workflow, navigating away and returning retains applied and working selections. The approved frontend-only draft uses sessionStorage, scoped to authenticated user and patient, retained across refresh and same-tab navigation, cleared on logout and invalidated at treatment-day rollover. Recovery after tab or browser closure is not guaranteed. Draft operations are not backend submission.

## Suggestions and catalog

The default shortlist targets four procedures, but four is a fill target, not a cap:

1. If the latest completed treatment of this complaint is within 30 clinic-local calendar days, show every distinct procedure from it first, even if there are more than four. Exactly 30 calendar days ago qualifies; 31 does not.
2. If fewer than four suggestions are available from that treatment, fill from this complaint's completed treatment history by frequency, then current-branch frequency, without duplicates. If the latest treatment is older than 30 days, rank this complaint's entire completed history by frequency before branch frequency instead of automatically prioritizing the latest treatment. A complaint without history starts with branch-common suggestions.
3. Count one occurrence for each completed treatment containing the procedure: each procedure may be selected only once per complaint in a treatment. Break equal historical frequency by most recent performance, then stable alphabetical name/code order. Do not use the patient's other complaints as a fallback.
4. Show relevant last-treatment dates and concise source labels such as Last treatment, Previously used, and Clinic common. Search covers the entire active catalog; provide a lightweight **Browse all** action. Show selected names on the complaint row even when they are outside the current shortlist.

Inactive procedures are not selectable for a new treatment. Historical inactive procedures may be displayed as clearly unavailable context, while normal searchable choices remain active. The backend must reject inactive procedures in new submissions.

## Individual Repeat Previous

Keep **Repeat Previous** visible and clickable; when unavailable, clicking explains why, such as no prior treatment or a last treatment outside the 30-day window. It uses the latest finalized/submitted treatment for the same complaint, including a distinct completed treatment earlier on the same calendar date. Frontend drafts are not repeat sources.

For an eligible complaint, Repeat Previous replaces its working selections with the prior procedures; Save & next or mobile Apply is still needed to apply them. This action is available on a Ready complaint too, but changes only working selections until explicitly saved. Cancel restores the prior applied selection; overwritten choices that were only unapplied are not recovered. For inactive historical procedures, keep unavailable procedures unselectable and explain their historical presence where relevant; do not assume an unspecified individual-repeat partial-copy interaction.

## Bulk Repeat Previous for All

The bulk action looks up the latest completed treatment **separately for each complaint selected today**. A complaint is ineligible if it is new, its latest treatment is older than 30 clinic-local calendar days, or it is already Ready. Do not add complaints that were not selected today. A Needs complaint is not skipped merely because it has unapplied working selections.

When eligible complaints exist, show a confirmation dialog listing affected complaints and relevant procedures, warning generally that unapplied selections will be discarded, and summarizing unavailable procedures. The warning need not identify which individual complaints have unapplied edits. Confirm replaces existing working selections for eligible Needs complaints. For a fully valid latest treatment, apply the copied procedures to the draft and move the complaint to Ready. Already Ready complaints are untouched. Final Submit, not this dialog, confirms today's care and sends it to the backend.

**Inactive-procedure exception:** When the latest treatment contains inactive procedures, copy only the active subset as unapplied working selections; the complaint remains under Needs a procedure until staff review and apply. Warn about unavailable procedures. If none remain active, there is nothing to populate and the complaint stays Needs. Do not silently make it Ready.

After a successful bulk action, show aggregate affected/copied and skipped counts in a toast, without per-row Repeated tags or individual skip reasons. The toast offers **Reset** for 10 seconds. Reset clears all procedure selections for complaints affected by that bulk operation, including any subsequent edits or Apply actions during the window, and returns them to Needs a procedure. It does not restore overwritten choices; complaints already Ready before the operation remain untouched. No previous-state snapshots or edit tracking are required; track affected complaint IDs in the frontend.

Disable Repeat Previous for All during the 10-second Reset window, then re-enable it regardless of whether new complaints were added. Final Submit invalidates Reset immediately. After the window, if no complaints qualify, clicking the enabled bulk action shows **No eligible complaints to repeat.** without opening confirmation. Bulk operations must not duplicate procedures or produce unintended changes merely from repeated invocation.

The sources do not explicitly define whether a complaint with no active procedures to copy counts as an affected complaint for Reset or the affected count. Resolve that edge during design; do not invent a count or silently clear its existing selections. Likewise, the 10-second window's behavior across refresh or navigation is not specified.

## Data and validation direction

The discussion calls for a batched response when the patient treatment workflow opens: selected/active complaints, each complaint's latest completed treatment and its procedures and dates, active/inactive catalog status, and complaint/branch frequency summaries. Reuse it when moving between complaints, refreshing missing or stale data as complaints change. Do not rely on a hard five-complaint maximum or pull every raw historical visit just to rank suggestions. Implementation details require codebase and data-model review.

Repeat is a frontend convenience. Finalized procedures and normal audit metadata are stored; no additional copied-from treatment, button-provenance field, or provenance table is required. No dedicated pre-implementation staff usability study or new MVP testing requirement was selected; no manual ranking adjustments or additional features are required.

## Scenarios to preserve

- Checking procedures for A and switching to B leaves A's choices unapplied and A in its existing readiness group. Returning to A retains the working choices; Save & next applies them.
- A recent latest treatment with five distinct procedures displays all five as suggestions; a recent treatment with three fills toward four using complaint history and then branch frequency. Recommendations are never automatically checked, and search and Browse all cover active catalog choices.
- The patient last attended for Neck, but Back was treated in a separate recent visit. Bulk Repeat obtains each selected complaint's own latest eligible treatment, not just the patient's last visit.
- A Needs complaint has unsaved selections and a fully active recent history. Confirmation warns generally of discarded edits; confirming replaces and applies the historical choices. It is not skipped merely because edits were unapplied.
- A recent treatment contains an inactive procedure. The active subset is copied as working selections, the warning is shown, and the complaint stays Needs until manually applied. An already Ready complaint is not overwritten by bulk Repeat.
- Within 10 seconds, staff edit or apply changes to a complaint affected by bulk Repeat, then choose Reset. All its procedure selections are cleared and it returns to Needs; unrelated and previously Ready complaints are untouched. After 10 seconds Reset is unavailable and bulk Repeat is enabled again.
- A prior treatment exactly 30 clinic-local calendar days ago is eligible; one 31 days ago is not. Each completed treatment containing a procedure contributes one frequency occurrence.

## Decision history and remaining boundaries

The 22 November handoff's rules to skip unapplied edits in bulk, show Repeated tags, immediately offer a persistent Undo button, and treat individual Repeat's interaction as fixed without later confirmation were superseded or clarified by the subsequent review and answers. The 23 November answer sheet resolves original Q01–Q40, with Q14 not applicable and Q35 closed by retaining the restrained active-row highlight described above. Its historical questionnaire choices and embedded next-step instructions are source material, not additional repository instructions.

Separate unresolved implementation or reconciliation questions include the Reset edge cases stated above, catalog and frequency behavior not specified by the answers, the treatment-day rollover convention, and comparison with Module 2. Do not infer schema, deployment, or a completed audit from these decisions.

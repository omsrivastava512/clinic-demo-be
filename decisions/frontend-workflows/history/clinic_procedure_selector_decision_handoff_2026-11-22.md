# Clinic App — Procedure Selector & Repeat-Procedure Workflow

**Decision handoff** · 22 November 2026  
**Scope:** Record procedures for complaints selected for today's physiotherapy treatment; desktop and mobile UX; history-aware procedure discovery; individual and bulk repetition of previously performed procedures.  
**Status:** Design handoff, **not** blanket authorization to implement. The status of each decision is recorded below.

> **Authority rule for this handoff:** A behavior the user proposed and the assistant agreed with is **ESTABLISHED**, even if not separately re-approved. A behavior introduced or advocated by the assistant without subsequent user agreement is **PROPOSED**. Contradicted earlier ideas are **REJECTED/SUPERSEDED**. Where the precise mechanics remain unsettled, use **OPEN**. Do not silently promote PROPOSED or OPEN items to accepted requirements.
>
> This handoff consolidates the design conversation, not a codebase audit. No assumption is made that the prototype's mock interactions already exist in the production React/Supabase application.

## 0. Executive decision register

| Area | Status | Decision |
|---|---|---|
| Overall layout | **ESTABLISHED** | **Layout 1 — Grouped queue**; desktop split view, mobile complaint list + overlay picker. |
| Queue groups | **ESTABLISHED** | **Needs a procedure** (none applied) above **Ready** (one or more applied). Focus on unfinished complaints. |
| Complaint row | **ESTABLISHED** | Entire row is clickable; show complaint identity and actual recorded procedure names. |
| Mobile selection | **ESTABLISHED** | Picker overlay; selection edits are temporary until **Apply to draft**; Cancel/X discards uncommitted edits. |
| Desktop selection | **ESTABLISHED** | Checkbox changes may remain as **unapplied working selections** when switching complaints; no implicit application and no immediate regrouping. Show an **Unapplied changes** indicator. |
| Desktop completion | **ESTABLISHED** | Add **Save & next** (next pending complaint), retaining direct navigation through left-side rows. |
| Desktop Save & next with no selection | **PROPOSED** | Keep current complaint and show inline validation rather than silently skipping it. |
| Review treatment | **ESTABLISHED** | Button stays clickable; redirects to an incomplete complaint with a specific validation message; actual progression waits until all are Ready. |
| Suggested checklist | **ESTABLISHED** | Default target **4 suggestions**, with a **latest-treatment exception**: show *all* procedures from the complaint's latest treatment when sufficiently recent, even if count exceeds 4. |
| Suggestions for old complaint | **ESTABLISHED** | After the 30-day recency threshold, prioritize complaint-specific **historical procedure frequency**, not merely the last treatment. |
| Entire catalog | **ESTABLISHED** | Search covers the complete active procedure catalog; suggestions are never a cap on what can be recorded. |
| Separate Browse all action | **PROPOSED** | Optional secondary fallback in addition to search; user questioned need for expansion when search exists. |
| Individual repeat | **ESTABLISHED (concept)** | Repeat the most recent procedures for **this complaint** into its working selection; age eligibility is complaint-specific. |
| Bulk repeat | **ESTABLISHED** | One action repeats the latest eligible procedures independently for each selected complaint; skips new, stale, already-Ready, and unapplied-edits cases. |
| Bulk UI | **ESTABLISHED** | **Do not use** dense per-complaint conflict-resolution table; prefer lightweight application + concise result feedback and visible **Repeated** tags. |
| Bulk confirmation/attestation exact interaction | **OPEN** | Must not present copied historical care as performed today without staff verification; whether explicit click itself is sufficient or a lightweight confirmation is needed was not finally decided. |
| Exact 30-day boundary, timestamps | **OPEN** | User selected a **30-day** rule; exact rolling-time vs calendar-date convention and handling of simultaneous/equal timestamps need specification. |
| Undo bulk action | **PROPOSED** | Quick Undo while draft remains editable; useful but not explicitly approved. |
| Collapsible group / status tabs / ledger | **REJECTED for default** | Additional UI/hiding/column compression offered insufficient value versus grouped queue. |

---

## 1. Business model and vocabulary — ESTABLISHED

- A patient has distinct **complaint records**. A visit can contain multiple selected complaints. Every complaint selected for today's treatment must receive **at least one actual performed procedure** from the catalog before treatment review proceeds.
- **Complaint** is not interchangeable with a diagnosis/catalog label. For instance, left-shoulder and right-shoulder impingement must remain separate complaint records; a recurring complaint may be treated on nonconsecutive patient visits.
- **Procedure** here refers to a catalog treatment recorded as performed for that complaint (e.g., Ultrasound, TENS, Physical exercise). Historic treatment records are sources for suggestions/copying, not evidence that the same treatment happened today.
- A patient's last **overall visit** is **not** necessarily the latest treatment of every complaint. This is central to the repetition algorithm.
- There is **no accepted hard maximum of five complaints per visit**. Five was discussed as a plausible, common small workflow; 24 complaints was only a robustness stress test, not a typical scenario. Also, five complaints, five procedures, and five separate 30-minute sessions are not equivalent.
- Existing clinical/business rules requiring manual recording and selection validation remain in force. The repeat features are shortcuts for a human recording performed treatment, **not** an autonomous clinical treatment recommendation engine.

### Working terms

- **Working selection:** currently checked procedures in the editor for a complaint, including unapplied changes. Switching desktop complaints must not discard these in-progress edits.
- **Applied selection:** procedures explicitly committed to the current visit's draft for that complaint.
- **Needs a procedure:** complaint with zero **applied** procedures for today's visit, even if it has retained working selections.
- **Ready:** complaint with at least one **applied** procedure for today's visit. This is a recording-completeness state, not a statement that care is clinically complete or that an invoice has been finalized.
- **Repeated:** provenance indicator that selected procedures were populated using the bulk repeat shortcut; it does not independently attest that care occurred.

## 2. Selected layout — ESTABLISHED

### Desktop: Layout 1 (Grouped queue)

- Two columns: **Today's complaints** and search on the left; active complaint's **procedure picker** and catalog search on the right.
- Left queue: **Needs a procedure** first; **Ready** second. No accordion needed, no status tabs, no ledger column.
- Entire complaint row (name, descriptions, recorded procedures, whitespace) must be one hit target. Click switches active complaint.
- Row displays complaint identity, location/side, treatment type, and **the actual procedure names** already recorded for today, in compact plain text (not a chip-heavy treatment ledger).
- The search on the left locates complaints; the right-hand search locates procedures. These are separate searches.
- Direct row selection is preserved even with a sequential **Save & next** action; staff can revisit a Ready complaint to correct it.
- Active complaint should be distinguishable from other rows. Specific styling/strong emphasis or a "Recording 1 of N" heading is **PROPOSED**, not an approved pixel-level specification.

### Mobile: list + overlay picker

- Keep grouped complaint list on screen initially.
- Tapping a complaint opens a modal-like overlay/bottom-sheet-style picker over a dimmed list, with complaint identity, search, checkbox options, **Apply to draft**, **Cancel**, and **X**.
- Checking procedures in the overlay changes a temporary selection. **Apply to draft** commits it to the visit draft; Cancel/X discards edits made during that opening and restores the last applied selection.
- Return to the same complaint-list scroll context after applying or canceling. Applying may move the complaint between groups according to readiness.
- Preserve mobile focus/accessibility and the ability to reach actions while the procedure list scrolls. Specific sticky-header/footer mechanics were **assistant-proposed** rather than separately approved.

### Why Layout 1 won

- The user prioritizes **unfinished work**. As complaints become Ready, they move below the unfinished queue and cease to demand attention.
- Collapsing Ready offers little: it is already below the pending queue and there is nothing important below Ready to reach. Collapsing Needs a procedure hides the task list that must be processed.
- Tabs conceal completed records and add context switching; the ledger improves side-by-side inspection but makes the procedure picker narrow and makes mobile chips busy.
- Avoid arbitrary line clamping or a fixed two-line preview rule until realistic data shows that recorded procedure-name previews genuinely interfere with scanning. That earlier cap was **withdrawn**, not approved.

## 3. Desktop working selections, explicit application, and Save & next

**ESTABLISHED workflow:**

1. Click Complaint A under Needs a procedure. The right panel shows A's procedure catalog checkboxes.
2. Check Ultrasound and TENS. They become A's **working selection**. **Do not move A to Ready merely because a checkbox was checked.**
3. Click Complaint B without pressing Save & next. A stays in **Needs a procedure**; A's Ultrasound/TENS working selection is retained. Show **Unapplied changes** on A so staff know why it has choices but is not Ready.
4. Return to A. Ultrasound and TENS remain checked. Press **Save & next** to **apply** A's working selection to today's visit draft, move A to Ready, and automatically focus the next pending complaint in the right-hand picker.
5. Staff can also click any complaint row directly to inspect/correct, including Ready complaints.
6. Edits to an already-Ready complaint should not cause instant jumping or overwrite its applied data merely because checkboxes were toggled. A change is unapplied until explicitly committed.

**Rationale:** Immediate regrouping on every checkbox toggling creates a moving target: a complaint jumps from Needs to Ready on first check and back again on last uncheck, while the operator is still editing it. Mobile already has an explicit Apply step; desktop needs similarly comprehensible commit semantics, without requiring a modal for every complaint. "Switch complaints" is **not** a hidden implicit save.

**PROPOSED / OPEN follow-through:**

- Behavior of Save & next with zero selected: inline error and stay on A (**assistant proposed**, not explicitly approved).
- Behavior when there are zero pending complaints: change primary CTA to **Review treatment** (**assistant proposed**).
- What happens to unapplied changes on Back/navigation, browser refresh, and leaving the procedure screen: **OPEN**. Do not silently mark them Ready. Draft persistence strategy also remains an engineering decision.
- The exact button label ("Save & next" vs "Apply & next") is not final at a copywriting level; user repeatedly favored **Save & next**.

## 4. Readiness and Review treatment validation — ESTABLISHED

- **Review treatment stays enabled/clickable** even when some complaints are incomplete; do **not** disable it with no explanation.
- Clicking Review treatment must check **applied** completeness. If any complaint is incomplete, focus the **first** incomplete complaint, show an actionable message (e.g., "Select a performed procedure for this complaint"), and prevent advancing to the actual review step.
- As the operator resolves one complaint, repeated Review attempts can direct them to the next unresolved one. Do not confuse a working but unapplied checkbox selection with Ready.
- If staff mistakenly included a complaint that was not treated today, they should remove that complaint from today's selected-complaints set; do not enter a fictitious procedure just to satisfy validation.

**Why:** The user specifically liked the existing mock behavior where an enabled action directs staff to the error. An unexplained disabled button obscures how to finish the task.

## 5. Procedure picker: history-aware initial four + full-catalog search

### ESTABLISHED ranking principles

- **Target 4 displayed procedures** in the default short suggestion view; **4 is a fill target, not a hard cap**.
- Rank at the level of the **same complaint record**, not just the patient's overall last visit or diagnosis text.
- All procedures recorded for the **latest completed treatment of that complaint**, **if within the 30-day recency window**, form the highest-priority group.
- **Display every unique procedure from that latest treatment even when this exceeds four.** Only after including the entire latest-treatment group, check whether the four-item fill target has been reached.
- **If the latest treatment supplies >= 4:** show that group and **do not add historical/clinic filler** to the initial list.
- **If the latest treatment supplies < 4:** fill remaining slots using historical frequency for this complaint and then common procedures in the clinic, excluding duplicates.
- **If the complaint's latest treatment is older than 30 days:** do not give automatic first priority to the last treatment. Instead rank by **historical occurrence/frequency for this same complaint**, then clinic frequency to fill to approximately four. The user explicitly argued that older isolated events are less predictive than recurring historical use.
- **If the complaint has no treatment history:** present clinic-common catalog procedures as the initial suggestions; do not treat it as eligible for repeat.
- Suggestions must remain **unchecked by default**. Recording performed treatment always needs a current-visit staff action.
- **Search covers the entire active catalog, not just the suggested top four.** A receptionist who knows the procedure name can search instead of scrolling or expanding a list. There is **no maximum number of procedures that may be selected** for a complaint.

### Exact examples — ESTABLISHED behavior

**Example A: latest treatment 5 days ago, 3 procedures**

Latest completed treatment of Complaint A recorded Ultrasound, TENS, and Physical exercise. Initial list begins with all three. A fourth distinct suggestion is filled by complaint-history frequency, falling back to clinic frequency if needed. None is prechecked.

**Example B: latest treatment yesterday, 4 procedures**

Latest treatment recorded Ultrasound, TENS, Infrared, and Physical exercise. Show exactly those four in the prioritized default list. No secondary "historical" or "clinic popular" group is needed to pad the list.

**Example C: latest treatment yesterday, 5 procedures**

Latest treatment recorded Ultrasound, TENS, Infrared, Physical exercise, and Interferential therapy. **Bypass the four-item target and show all five.** Do not hide the fifth behind "+1 more"; do not add unrelated filler.

**Example D: last treatment 42 days ago**

Do **not** automatically elevate all procedures from that last treatment. Rank based on how often procedures have actually been used for **this complaint** over its historical treatments, then clinic popularity. All are only suggestions; staff manually selects procedures for today.

**Example E: user needs an unlisted procedure**

The short list does not contain Wax therapy. Typing "wax" in procedure search must still find the catalog entry. The shortlist is not a whitelist. A separate **Browse all** option is still **PROPOSED**; the user argued search may make an extra "+N more" disclosure unnecessary.

### Remaining ranking details — PROPOSED / OPEN

- The assistant earlier suggested **patient-wide treatment history** between complaint-history frequency and clinic frequency; the user did **not** explicitly ratify that extra fallback. **PROPOSED**, not required.
- Frequency time window, weighting, ties, inactive services, and whether clinic frequency is branch-specific are **OPEN**.
- Showing the actual last-treatment date next to historical suggestions is **PROPOSED**, although it would improve interpretability.
- Recency cutoff is a pragmatic UX heuristic, **not a medically validated rule**; keep it configurable rather than hardcoding clinical meaning into "30 days" (**assistant recommendation; PROPOSED for implementation detail**).
- A procedure recorded historically but now inactive/unavailable in the current catalog needs safe handling. Filtering/disclosing unavailable items is **PROPOSED**; no silent selection of invalid procedures.

## 6. Individual complaint-level Repeat — ESTABLISHED concept

- The right-side procedure panel should offer an action to reuse procedures **from the latest completed treatment of this exact complaint**, whether or not that treatment occurred in the patient's most recent overall visit.
- Eligibility is based on this complaint's own most recent treatment: if it is **older than 30 days**, staff should **select manually**, rather than automatically repeat a stale set.
- Invoking individual Repeat copies previous procedure choices into the **working selection**; they are not applied/Ready until an explicit current-visit action, such as **Save & next**.
- The action should not mysteriously disappear without explanation for a particular complaint. The user observed this in the mock-up (e.g., a repeat control available for ACL reconstruction but absent on ankle sprain) and wanted the absence explained.

**PROPOSED UI treatment:** Keep a consistent repeat action area; for an ineligible complaint, display a disabled "Repeat unavailable" control plus a visible reason such as "Last treated 42 days ago; select procedures manually." The assistant proposed this rather than removing the action or using an unlabeled eye icon. The user has **not separately approved that exact rendering**.

**OPEN:** If staff already have working selections and invoke individual Repeat, should it replace, merge, prompt, or refuse? The assistant suggested protecting existing selections but the precise single-complaint conflict behavior is **not established**. Do not silently overwrite.

## 7. Bulk "Repeat last visit" — revised established semantics

### Core model — ESTABLISHED

This is **not** a single previous-visit copy. For **each complaint selected today**, look up its **own** latest completed treatment and consider copying procedures from that complaint-specific treatment. The button is patient-level in scope but the lookup is per-complaint.

**Eligible:** Selected today; previous completed treatment for this complaint exists; that treatment is within the 30-day window; complaint has **no applied procedures today**; complaint has **no unapplied working changes**; there are repeatable catalog procedures.

**Skipped without modification:**

1. **New complaint:** no prior treatment for this complaint.
2. **Stale complaint:** most recent complaint treatment is older than 30 days.
3. **Already Ready:** today's complaint already has applied procedures. No overwriting.
4. **Has unapplied edits:** user has started selecting today's procedures but not applied them. No overwriting or silent merging.
5. **Not selected today:** complaint exists in history but is absent from today's selected complaints. Do not add it.
6. **No valid repeatable catalog procedures:** engineering edge case; appropriate handling remains proposed/open.

**After an eligible bulk application:** Copied procedures become applied in today's treatment draft and affected complaints move to **Ready**, with a small **Repeated** provenance tag. All others stay in their previous state. The bulk action should work as a single efficient shortcut; no need to manually open each successfully copied complaint.

**Clinical accuracy condition:** Historical treatment data alone never proves a procedure occurred today. Staff must use bulk repeat only to record services actually performed, and the interface must not misrepresent a suggestion as a fact. Whether a lightweight explicit attestation is required **in addition to the bulk-button click** is **OPEN**; a dense preview dialog is **not accepted**.

### Examples — ESTABLISHED

**Example 1: alternating complaints / different sessions**

- Monday morning: Back complaint treated (Ultrasound, TENS).
- Monday evening: Neck complaint treated (Infrared).
- Tuesday: Back and Neck are both selected for treatment.
- Bulk repeat finds **Back's** Monday morning procedures and **Neck's** Monday evening procedure independently. It must not treat Monday evening Neck as the only relevant "last visit" and fail to copy Back.

**Example 2: complaint B returns after a month**

- Visit 1: A and B treated.
- Subsequent visits: A and newly introduced C are treated; B is absent.
- B reappears today after **more than 30 days** without treatment of **B**.
- A/C may qualify according to their **own** recent complaint treatments. B is **ineligible for Repeat** and needs manual selection, even though the patient visited recently for A/C.

**Example 3: six complaints, different skip reasons**

| Today's complaint | Past treatment for this complaint | Today's draft status | Bulk outcome |
|---|---|---|---|
| Lower back | Earlier today | Empty | **Repeat → Ready** |
| Neck | 3 days ago | Empty | **Repeat → Ready** |
| Right shoulder | 8 days ago | Already Ready | **Skip: already recorded** |
| Left ankle | 12 days ago | Working selection not applied | **Skip: unapplied edits** |
| Knee | 42 days ago | Empty | **Skip: too old** |
| Wrist | None | Empty | **Skip: no history** |

Outcome: **2 complaints repeated**, 4 skipped (one each for already ready, unapplied, outdated, and new). Only the two changed complaints gain a Repeated tag. This count refers to complaints updated, **not** the number of procedures copied.

### Bulk UI and feedback — ESTABLISHED direction

- **Reject the earlier dense table/modal** that listed matching counts, per-row Keep/Replace/Merge actions, and a separate multi-step review. It imposes more reading and decisions than the task saves.
- Preferred action: click a simple bulk Repeat control; apply only to eligible untouched complaints; use a short toast/banner summarizing **how many complaints changed and why others were skipped**; show a lightweight **Repeated** indicator on affected complaint rows.
- Staff should be able to immediately inspect or correct a repeated complaint by opening its existing procedure editor.
- No default Keep/Replace/Merge conflict wizard. Protect existing applied and unapplied choices by **skipping** them rather than asking a receptionist to resolve each conflict.
- A **small confirmation dialog** was mentioned by the user as an acceptable lighter alternative *if confirmation is actually needed*, not as a requirement to build another modal. Exact trigger/copy is **OPEN**.
- **Undo bulk apply** was proposed by the assistant and has not yet been explicitly accepted. **PROPOSED**, not a required control.

### Button labeling — OPEN

The current mock uses **"Repeat last visit"**, but its actual behavior must be **"repeat each complaint's most recent eligible treatment"**. A clearer label such as **"Repeat recent procedures"** was **assistant-proposed**, not expressly approved. Whatever label is chosen, avoid suggesting that one patient-wide previous visit is used for all complaints.

## 8. State transitions and non-overwrite invariants

| User action | Working selections | Applied procedures / readiness | Notes |
|---|---|---|---|
| Check/uncheck in active desktop picker | Update current complaint's working selections | **No change yet** | Active row stays stationary; indicate unapplied changes. |
| Switch desktop complaint | Retain prior complaint's working selections | **No implicit save** | Prior complaint stays in its currently applied readiness group. |
| Save & next (valid complaint) | Commit working to applied | Move to Ready if >=1 applied procedure | Advance right panel to next pending complaint. |
| Open mobile picker; edit | Temporary overlay selections | **No change until Apply** | Cancel/X discards temporary overlay edits. |
| Mobile Apply to draft | Commit overlay selections | Recompute Ready/Needs | Restore list context. |
| Click Review treatment when incomplete | Leave unapplied choices unapplied | Block actual progression, focus missing complaint | Error explains what to record. |
| Individual Repeat | Populate complaint's working selection | **Do not mark Ready automatically** | Existing-selection conflict behavior OPEN. |
| Bulk Repeat | Only on eligible empty/untouched complaints | Copy into applied draft; mark each affected complaint Ready | Skip other complaints; show Repeated provenance. |
| Re-run Bulk Repeat | Should not duplicate previously copied procedures | Already Ready complaints are skipped | **Idempotent backend enforcement** is an assistant-proposed engineering safeguard. |

**Important:** A Ready complaint with new *unapplied* edits remains Ready according to its last applied selections until staff commits the changes. It must nevertheless be **skipped by bulk repeat** because the user is editing it. Exact handling of committing a newly empty selection and of saving edited Ready complaints remains an implementation detail to specify.

## 9. Non-goals / guardrails

- Do **not** automatically copy historic invoices, payments, fee rules, packages, charges, or complaints from the previous visit. Only appropriate procedure selections are in scope.
- Do **not** precheck recommended procedures simply because they appeared historically.
- Do **not** automatically add a complaint that was treated previously but not selected today.
- Do **not** equate patient-wide most recent visit with most recent treatment of every complaint.
- Do **not** treat four suggestions as the maximum permissible procedures.
- Do **not** assume typical visit sizes justify a hard five-complaint limit.
- Do **not** show a dense comparison/merge modal as the default bulk-repeat interaction.
- Do **not** instantly move desktop rows between groups while staff are actively checking boxes.
- Do **not** silently replace today's applied procedures or unapplied working choices.
- Do **not** treat a history-derived suggestion/copy as a clinically verified treatment without staff action.

## 10. Implementation and testing guidance — mostly PROPOSED

The user asked how to validate ranking **before** implementing production history lookup. The agreed evaluation direction was to compare a current full-list picker with a history-prioritized shortlist using a clickable, mocked prototype and realistic treatment scenarios. Detailed test mechanics below are **assistant proposals** rather than required release criteria:

1. Use 5–8 realistic complaint scenarios, including a repeat treatment, no history, >30-day gap, different procedures today, and a case where the correct procedure is **not** in the top four.
2. Let actual reception/clinic staff perform comparable recording tasks in a full-list picker and the prioritized picker; alternate order to reduce learning bias.
3. Measure completion time, omissions/mis-selections, use of search, unnecessary scroll/clicks, and whether staff can find an un-suggested procedure.
4. Ranking passes practical evaluation only if faster task performance does **not** produce more wrong or omitted selections. Small samples establish usability signals, not statistical proof.
5. The sequential **Save & next** interaction was considered an intuitively worthwhile convenience; the user did **not** require a dedicated pre-implementation user test for it.

**Engineering design suggestions (not approved as architecture):** use stable complaint record IDs for matching, immutable current-visit draft state, separate working/applied state, catalog-validity filtering, audit metadata for copied procedure IDs/source treatment and acting staff, transaction-safe bulk update, idempotent writes, and tests covering midnight-boundary timestamps and duplicate clicks. Existing project Supabase/PostgreSQL choices are context, **not** a license to modify schema without review.

## 11. Open decisions / questions for the next design pass

These are deliberately **not settled by the handoff**:

1. **30-day clock:** Compare exact elapsed duration (e.g., 720 hours), date differences in clinic timezone, or another clinic-specific rule? Is *exactly 30 days* eligible? User's examples support *over 30 = ineligible*; exact timestamp semantics remain open.
2. **Bulk attestation:** Does clicking an explicitly worded bulk-repeat button itself serve as affirmation that the procedures were performed today, or is a small confirmation required? Avoid the rejected table/wizard.
3. **Individual Repeat with working selections:** Keep, replace, merge, or prompt? No silent overwrites.
4. **Handling active Ready edits:** If staff uncheck the last applied procedure and press Save, how exactly are completeness, button behavior, and placement handled? The governing rule is zero applied → Needs.
5. **Unapplied draft lifetime:** What persists across complaint switches versus screen navigation, refresh, or resumed sessions? How to warn about loss of unapplied changes?
6. **Procedure frequency:** Full lifetime vs recent window; weighting/ties; patient-wide fallback, clinic-wide vs branch-wide frequency; filtering inactive services.
7. **Single-complaint unavailable action presentation:** Disabled control with explanatory text is proposed; user requires consistent discoverability/reason, not a specific eye-icon or disabled-button treatment.
8. **Bulk control label:** Keep "Repeat last visit" or rename to express complaint-specific source?
9. **Undo:** Whether to provide bulk Undo, and how to avoid overwriting later manual edits if it is offered.
10. **Visual implementation details:** Exact active-row emphasis, sticky mobile elements, preview wrapping, repeat tags, toasts, empty and error states.

## 12. Condensed acceptance scenarios for future implementation

These represent approved behaviors unless a line is explicitly marked as proposed/open:

- **AS-01 — Desktop no jump:** Checking one procedure in the right panel does not move the active complaint from Needs to Ready; an unapplied indicator can appear.
- **AS-02 — Switch without commit:** Switching from A to B retains A's checkbox choices but leaves A pending until explicit Save & next.
- **AS-03 — Explicit completion:** Save & next applies A's procedures, moves A to Ready, and navigates to the next pending complaint.
- **AS-04 — Mobile cancel:** Mobile overlay Cancel/X rolls back edits made since opening; no readiness change.
- **AS-05 — Mobile apply:** Mobile Apply commits and regroups, restoring the user's list context.
- **AS-06 — Review validation:** Review treatment remains clickable and directs the user to missing procedures rather than silently preventing clicks.
- **AS-07 — Four-slot bypass:** A recent same-complaint treatment containing five distinct procedures yields five initial suggestions, not four.
- **AS-08 — Fill only if short:** A recent same-complaint treatment with four procedures produces no filler; with three produces one additional suitable suggestion (when available).
- **AS-09 — Stale rank change:** After >30 days, historical frequency for that complaint outranks last-treatment order.
- **AS-10 — Search:** A valid catalog procedure not in the visible shortlist can still be found and selected by search.
- **AS-11 — Alternating complaints:** If the patient's latest visit treated Neck, bulk repetition can still find an earlier recent Back treatment for the Back complaint.
- **AS-12 — New complaint:** No previous treatment for this complaint means no repeat; it stays Needs until manually recorded.
- **AS-13 — Old complaint:** Complaint last treated >30 days ago cannot be bulk-repeated; it stays Needs until manual selection.
- **AS-14 — Protected selections:** Already-Ready and unapplied-changes complaints are skipped without overwrite in bulk repeat.
- **AS-15 — Missing complaint today:** A complaint in history but not selected today is never added by bulk repeat.
- **AS-16 — Bulk outcome:** If two of six selected complaints qualify, only those two become Ready; show a concise "2 repeated / 4 skipped" explanation and tags on changed rows, not a conflict table.
- **AS-17 — Historical data never preselected:** Ranking a procedure never checks it automatically; an individual Repeat still requires subsequent application.
- **AS-18 — Attestation (OPEN mechanism):** The system must not falsely state that a copied historical procedure was performed today without a present-day staff confirmation/action; the exact lightweight mechanism still needs sign-off.

---

## 13. Instruction to a future assistant or Codex

Treat **ESTABLISHED** as the product decision baseline. If a previously suggested design contradicts this handoff, prefer the latest established rule here: specifically, complaint-specific recency, the four-item bypass, no automatic desktop regrouping, no large bulk merge dialog, and protection of existing selections. Do not implement items marked **PROPOSED** or **OPEN** as though they are approved. Ask about unresolved choices only when required to avoid changing clinical or draft-save semantics. Before writing production code, inspect the real frontend state flow and backend data model; prototypes and screenshots are not proof of implementation. Do not modify schema, billing, or historic records merely to satisfy UI shortcuts.

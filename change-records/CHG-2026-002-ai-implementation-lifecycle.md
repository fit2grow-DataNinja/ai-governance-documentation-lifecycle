# Change record — CHG-2026-002: AI Implementation Lifecycle pathway

**Record ID:** CHG-2026-002  
**Status:** Closed; released 17 December 2026  
**Change class:** Material  
**Opened by / date:** Portfolio owner request / 17 December 2026  
**Decision owner:** Balázs Bogda, portfolio owner  
**Reviewer:** Portfolio owner; independent review not recorded  
**Release:** AI Enablement Method PR #2 merged 17 December 2026

## 1. Trigger and request

- **Trigger:** Owner-directed method development following review of Microsoft Responsible AI materials.
- **Originating source or evidence:** Microsoft Responsible AI Standard v2 — General Requirements (external release, June 2022); Microsoft Responsible AI Impact Assessment Template (June 2022); Microsoft Responsible AI Impact Assessment Guide (June 2022); owner discussion in ChatGPT, 17 December 2026.
- **Why review is needed:** Microsoft’s requirements are organized by Responsible AI Goals, while their work spans assessment, design, evaluation, release, documentation, and monitoring. The existing seven-step pathway ends at pilot evaluation and a next-step decision, so it does not explicitly describe full-lifecycle implementation.
- **Requested action / expected outcome:** Add an eight-step proposed AI Implementation Lifecycle; map the clearly scoped task / early pilot and full-lifecycle pathways to the shared lifecycle steps; link the new documents from the method README and repository map.

## 2. Baseline affected

| Controlled item / repository | Current baseline | Reason it may be affected |
|---|---|---|
| AI Enablement Method | Main release commit 0a2715124530687f85682e28356b29660898d30d; previous seven-step baseline 9899ae8e1479e2529280688031fa3acb4e44cc53 | Add a full-lifecycle pathway and use-case mapping; revise pathway descriptions and links. |
| AI Governance Documentation Lifecycle | Main register and method-specific application guide updated 17 December 2026 | Record the change and align central lifecycle tracking and local application guidance. |

## 3. Impact analysis

| Item / project / interface | Impact | Rationale and evidence | Required action, owner, due point |
|---|---|---|---|
| Method README | Affected | Current description identified only the seven-step pathway and described a larger-use-case pathway as future work. | Updated to link and distinguish both pathways. |
| Method repository map | Affected | Scope, pathway selection, and status statements needed to reflect the proposed full-lifecycle pathway. | Updated links, scope, and status. |
| New lifecycle and mapping documents | Affected | Required by the owner-approved proposal. | Added under pathways/; proposed, pending validation through use. |
| Method local lifecycle guide | Affected | Its pathway scope statement became outdated. | Updated to describe both pathways and limits. |
| Controlled-document register | Affected | DOC-MTH-001 needed to reflect the added files, status, and change record. | Updated to the released baseline and linked this record. |
| AI Governance Frameworks | Not affected | No framework interpretation, source inventory, matrix, or governance template changed. Microsoft documents are cited as inputs in the method proposal. | No repository update. Reconsider if framework requirements or interpretations are altered. |
| AI Organizational Readiness | Not affected | No readiness dimensions or criteria changed. | No repository update. |
| AI Services Portfolio and repository-map diagram | Not affected | The method repository’s diagram represents repository relationships, not the use-case lifecycle sequence; no portfolio claim or diagram asset changed in PR #2. | No repository update. Reconsider if the portfolio publishes pathway claims or a lifecycle diagram. |
| Existing applied projects and assessments | Not affected at this stage | No project assessment is identified as having used the new pathway; S02 predates the method. The new pathway remains proposed and has not been applied. | No retrospective reassessment. Apply a recorded pathway and method revision to future eligible work. |
| Pathway-selection criteria | Not changed | The mapping shows connection points but does not define formal criteria for borderline or mixed-scope cases. | Keep criteria open for future method work; do not infer them from the table. |

**Scope limits, assumptions, and unresolved questions:** This change proposes a generic full-lifecycle sequence informed in part by Microsoft’s 2022 RAI materials. It does not claim Microsoft endorsement, conformance, or completeness. Pathway-selection criteria, detailed evidence expectations, and supporting templates remain to be developed and validated through use.

## 4. Decision and authorization

- **Decision:** Revise.
- **Decision rationale:** Keep the existing seven-step pathway for clearly scoped tasks and early pilots, and add an eight-step full-lifecycle pathway with explicit operation, monitoring, reassessment, feedback, and retirement.
- **Domain/legal/security/privacy review required?:** No external legal or framework interpretation changes. The Microsoft RAI documents are cited as source inputs; the method proposal expressly avoids claiming conformance.
- **Authorization and date:** Balázs Bogda requested the method-repository files on 17 December 2026, approved PR #2, and authorized updating the central records and then merging PR #2 on 17 December 2026. Authorized scope: the AI Enablement Method pathway, mapping, README, repository map, and related central change record, register, and local lifecycle guide.
- **Interim instruction or withdrawal needed?:** Continue to label the new pathway as proposed and not validated until use and review support a status change.

## 5. Implementation and verification

- **Method PR:** [PR #2 — Add proposed AI Implementation Lifecycle pathway](https://github.com/fit2grow-DataNinja/ai-enablement-method/pull/2), merged 17 December 2026.
- **Files/repositories changed:**  
  - ai-enablement-method: pathways/ai-implementation-lifecycle.md, pathways/lifecycle-connected-to-use-cases.md, README.md, REPOSITORY-MAP.md.  
  - ai-governance-documentation-lifecycle: this change record, registers/controlled-document-register.md, and repository-processes/ai-enablement-method.md.
- **Released method commit:** 0a2715124530687f85682e28356b29660898d30d.
- **Review checks performed:** Checked the eight agreed steps, early-pilot versus full-lifecycle mapping, feedback routing, retirement mention, status and source claims, README/map links, and impact dispositions. Read back the four changed method files on main after merge and updated the controlled-document register to the released baseline.
- **Independent review or documented self-review:** Owner reviewed and approved PR #2 in ChatGPT; no independent reviewer recorded.
- **Verification results:** PR #2 reports successful merge. The four method files are present on main. The new pathway and mapping retain proposed/unvalidated status; README and repository map link to them. The central application guide, register, and change record are updated. No software test suite was run because this is documentation-only.
- **Affected owners notified:** Portfolio owner is the requester and decision owner; PR #2 and this change record provide the review and release record.
- **Project reassessments/corrections completed or assigned:** None required now; reassess a project only if it adopts the pathway and its scope or decisions make the change relevant.

## 6. Closure and follow-up

- **Closure decision / date:** Closed on 17 December 2026 after PR #2 was merged and the central register was updated.
- **Unresolved actions, owner, due point:** Validate the pathway through use; develop pathway-selection criteria, evidence expectations, and supporting templates as separate method work.
- **Next review trigger or date:** First application; material applied-use finding; definition of selection criteria; or relevant change to source requirements.
- **Related source records and local change logs:** Microsoft Responsible AI Standard v2, Impact Assessment Template, and Impact Assessment Guide, all externally released June 2022; AI Enablement Method PR #2.
- **Lessons or process/template improvement proposal:** Record the connection between goal-based framework requirements and the method’s sequential lifecycle pathway; preserve the distinction between the two.

## Change history

| Date | Version/status | Summary | Reason/source/evidence | Author/reviewer |
|---|---|---|---|---|
| 17 December 2026 | Closed; released | Released an eight-step full-lifecycle pathway and use-case mapping; updated central application guide and controlled-document register | Owner discussion, Microsoft RAI source documents, PR #2, and released method commit 0a2715124530687f85682e28356b29660898d30d | Portfolio owner |

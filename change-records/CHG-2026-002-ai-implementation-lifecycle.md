# Change record — CHG-2026-002: AI Implementation Lifecycle pathway

**Record ID:** CHG-2026-002  
**Status:** Approved; implementation in progress  
**Change class:** Material  
**Opened by / date:** Portfolio owner request / 17 December 2026  
**Decision owner:** Balázs Bogda, portfolio owner  
**Reviewer:** Portfolio owner; independent review not recorded  
**Target release or review date:** Before merge of AI Enablement Method PR #2

## 1. Trigger and request

- **Trigger:** Owner-directed method development following review of Microsoft Responsible AI materials.
- **Originating source or evidence:** Microsoft Responsible AI Standard v2 — General Requirements (external release, June 2022); Microsoft Responsible AI Impact Assessment Template (June 2022); Microsoft Responsible AI Impact Assessment Guide (June 2022); owner discussion in ChatGPT, 17 December 2026.
- **Why review is needed:** Microsoft’s requirements are organized by Responsible AI Goals, while their work spans assessment, design, evaluation, release, documentation, and monitoring. The existing seven-step pathway ends at pilot evaluation and a next-step decision, so it does not explicitly describe full-lifecycle implementation.
- **Requested action / expected outcome:** Add an eight-step proposed AI Implementation Lifecycle; map the clearly scoped task / early pilot and full-lifecycle pathways to the shared lifecycle steps; link the new documents from the method README and repository map.

## 2. Baseline affected

| Controlled item / repository | Current baseline | Reason it may be affected |
|---|---|---|
| AI Enablement Method | Main baseline at PR #2 base 0e90ac474cdb9979ca723a070aed039dbe461d9f; proposed PR #2 head adf9522a0a056d9ab2037af2577564716b36d581 | Add a full-lifecycle pathway and use-case mapping; revise pathway descriptions and links. |
| AI Governance Documentation Lifecycle | Current main register and method-specific application guide | Record the change and align central lifecycle tracking and local application guidance. |

## 3. Impact analysis

| Item / project / interface | Impact | Rationale and evidence | Required action, owner, due point |
|---|---|---|---|
| Method README | Affected | Current description identifies only the seven-step pathway and describes a larger-use-case pathway as future work. | Link and distinguish both pathways; method owner; before release. |
| Method repository map | Affected | Its scope, pathway selection, and status statements need to reflect the proposed full-lifecycle pathway. | Update links, scope, and status; method owner; before release. |
| New lifecycle and mapping documents | Affected | Required by the owner-approved proposal. | Add under pathways/; method owner; proposed, pending validation. |
| Method local lifecycle guide | Affected | Its pathway scope statement becomes outdated. | Describe both pathways and limits; portfolio process owner; before release. |
| Controlled-document register | Affected | DOC-MTH-001 must reflect the added files, status, and change record. | Update baseline and dependencies; portfolio process owner; before release and after merge. |
| AI Governance Frameworks | Not affected | No framework interpretation, source inventory, matrix, or governance template is being changed. Microsoft documents are cited as inputs in the method proposal. | No change; reconsider if framework requirements or interpretations are altered. |
| AI Organizational Readiness | Not affected | No readiness dimensions or criteria are changed. | No change. |
| AI Services Portfolio and repository-map diagram | Not affected | The method repository’s diagram represents repository relationships, not the use-case lifecycle sequence; no portfolio claim or diagram asset is changed in PR #2. | No change; reconsider if the portfolio publishes pathway claims or a lifecycle diagram. |
| Existing applied projects and assessments | Not affected at this stage | No project assessment is identified as having used the new pathway; S02 predates the method. The new pathway is proposed, not adopted. | No retrospective reassessment. Apply a recorded pathway and method revision to future eligible work. |
| Pathway-selection criteria | Not changed | The mapping shows connection points but does not define formal criteria for borderline or mixed-scope cases. | Keep criteria open for future method work; do not infer them from the table. |

**Scope limits, assumptions, and unresolved questions:** This change proposes a generic full-lifecycle sequence informed in part by Microsoft’s 2022 RAI materials. It does not claim Microsoft endorsement, conformance, or completeness. The pathway-selection criteria, detailed evidence expectations, and supporting templates remain to be developed and validated through use.

## 4. Decision and authorization

- **Decision:** Revise.
- **Decision rationale:** Keep the existing seven-step pathway for clearly scoped tasks and early pilots, and add an eight-step full-lifecycle pathway with explicit operation, monitoring, reassessment, feedback, and retirement.
- **Domain/legal/security/privacy review required?:** No external legal or framework interpretation changes. The Microsoft RAI documents are cited as source inputs; the method proposal expressly avoids claiming conformance.
- **Authorization and date:** Balázs Bogda requested the method-repository files on 17 December 2026, approved PR #2, and authorized updating the central records and then merging PR #2 on 17 December 2026. Authorized scope: the AI Enablement Method pathway, mapping, README, repository map, and related central change record, register, and local lifecycle guide.
- **Interim instruction or withdrawal needed?:** Continue to label the new pathway as proposed and not validated until use and review support a status change.

## 5. Implementation and verification

- **Method PR:** [PR #2 — Add proposed AI Implementation Lifecycle pathway](https://github.com/fit2grow-DataNinja/ai-enablement-method/pull/2).
- **Files/repositories changed:**  
  - ai-enablement-method: pathways/ai-implementation-lifecycle.md, pathways/lifecycle-connected-to-use-cases.md, README.md, REPOSITORY-MAP.md.  
  - ai-governance-documentation-lifecycle: this change record, registers/controlled-document-register.md, and repository-processes/ai-enablement-method.md.
- **New version/status/source baseline:** Method pathway remains proposed; no semantic method version assigned. PR #2 head: adf9522a0a056d9ab2037af2577564716b36d581.
- **Review checks performed:** Check the eight agreed steps, early-pilot versus full-lifecycle mapping, feedback routing, retirement mention, status and source claims, README/map links, and impact dispositions. Verify the final method files after merge.
- **Independent review or documented self-review:** Owner reviewed and approved PR #2 in ChatGPT; no independent reviewer recorded.
- **Verification results:** Pending method PR merge and post-merge read-back.
- **Affected owners notified:** Portfolio owner is the requester and decision owner; PR #2 provides the review record.
- **Project reassessments/corrections completed or assigned:** None required now; reassess a project only if it adopts the pathway and its scope or decisions make the change relevant.

## 6. Closure and follow-up

- **Closure decision / date:** Pending PR #2 merge and final register update.
- **Unresolved actions, owner, due point:** Validate the pathway through use; develop pathway-selection criteria, evidence expectations, and supporting templates as separate method work.
- **Next review trigger or date:** First application; material applied-use finding; definition of selection criteria; or relevant change to source requirements.
- **Related source records and local change logs:** Microsoft Responsible AI Standard v2, Impact Assessment Template, and Impact Assessment Guide, all externally released June 2022; AI Enablement Method PR #2.
- **Lessons or process/template improvement proposal:** Record the connection between goal-based framework requirements and the method’s sequential lifecycle pathway; preserve the distinction between the two.

## Change history

| Date | Version/status | Summary | Reason/source/evidence | Author/reviewer |
|---|---|---|---|---|
| 17 December 2026 | Approved; implementation in progress | Approved an eight-step full-lifecycle pathway and use-case mapping; central updates and method PR merge authorized | Owner discussion, Microsoft RAI source documents, and PR #2 | Portfolio owner |

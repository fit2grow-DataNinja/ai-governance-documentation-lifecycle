# Change record — CHG-2026-001: AI Enablement Method pathway and approval boundary

**Record ID:** CHG-2026-001  
**Status:** Closed; released 14 December 2026  
**Change class:** Material  
**Opened by / date:** Portfolio owner request / 14 December 2026  
**Decision owner:** Balázs Bogda, portfolio owner  
**Reviewer:** Portfolio owner; independent review not recorded  
**Target release or review date:** Upon completion of cross-repository pull-request review

## 1. Trigger and request

- **Trigger:** Applied method-design review and owner direction.
- **Originating source or evidence:** Owner-provided seven-step “Working Approach to AI Solutions” and subsequent scope clarification in ChatGPT, 14 December 2026.
- **Why review is needed:** The former six-step sequence was not the agreed practical workflow and did not clearly limit its use to scoped tasks and early pilots.
- **Requested action / expected outcome:** Replace the six-step sequence with the seven-step scoped-task/early-pilot pathway; state that a separate, more robust pathway for larger or complex use cases is future work; clarify how applied lessons reach the method through lifecycle review; require explicit prior owner approval for AI-assisted repository writes unless an explicit bounded waiver is given.

## 2. Baseline affected

| Controlled item / repository | Current baseline | Reason it may be affected |
|---|---|---|
| AI Enablement Method | main commit 394e0613193b8b0e04a295222c569874ccb71e27 | Method sequence, scope, repository map, and feedback depiction change. |
| AI Governance Documentation Lifecycle | main commit dcfeac5dee041b05f7697b9ba78399d60a895d88 | Add an explicit approval boundary for AI-assisted and agent-performed writes; record and register the method change. |
| AI Services Portfolio | main commit efe1fca80a87080e2d8f48338957cba6eeb63c5a | Its README uses a display copy of the canonical method diagram. |

## 3. Impact analysis

| Item / project / interface | Impact | Rationale and evidence | Required action, owner, due point |
|---|---|---|---|
| Method README | Affected | Replace six-step sequence; define current pathway scope and future larger-use-case pathway boundary. | Updated on method review branch; portfolio owner to review before merge. |
| Method repository map | Affected | Align pathway scope, information flow, provenance, feedback, and owner-approval boundary. | Updated on method review branch; portfolio owner to review before merge. |
| Canonical method diagram | Affected | Clarify that applied work yields candidate lessons and method updates require lifecycle review and owner approval; diagram remains an architecture map, not the seven-step workflow. | Updated on method review branch. |
| Lifecycle process and method-specific guide | Affected | Define explicit prior approval for AI/agent repository writes and state method pathway boundaries. | Updated on lifecycle review branch. |
| Controlled-document register | Affected | Add a controlled item for the method pathway and map; leave broader repository inventory incomplete for the planned later inventory step. | Updated on lifecycle review branch. |
| AI Services Portfolio README and display diagram | Affected | Keep diagram copy aligned and link lifecycle control separately below the image. | Updated on portfolio review branch. |
| AI Governance Frameworks | Not affected | No framework interpretation, source record, or governance template is changed. | No repository update; review if future pathway design changes framework application. |
| AI Organizational Readiness | Not affected | No readiness dimensions or criteria are changed; pathway scope remains limited and criteria are still developing. | No repository update; review when the larger-use-case pathway is designed. |
| S02 variants, RAG, and A/B testing recreation | Not affected at this stage | S02 predates the method; RAG and A/B remain in progress; no dated method-led assessment was identified. | No retrospective reassessment. Apply a recorded pathway and method commit to eligible future cases. |
| Larger-use-case pathway and routing criteria | Not changed | Owner direction is to develop this separately; its steps and selection criteria remain undefined. | Preserve as future work; do not infer or draft steps in this change. |

**Scope limits, assumptions, and unresolved questions:** This change defines only the initial scoped-task/early-pilot pathway. It does not define a broader strategy/adoption engagement process, the more robust larger-use-case pathway, or criteria for routing between pathways.

## 4. Decision and authorization

- **Decision:** Revise.
- **Decision rationale:** The seven-step workflow matches the agreed scope and sequence. A separate future pathway avoids presenting a bounded pilot process as sufficient for larger or more complex use cases. Candidate lessons remain subject to lifecycle review and owner approval.
- **Domain/legal/security/privacy review required?:** No external legal or framework interpretation changes. The lifecycle approval rule is a portfolio process control; domain review remains required where a future change affects domain content.
- **Authorization and date:** Balázs Bogda explicitly approved the repository update in ChatGPT on 14 December 2026, including implementation and release of this scoped change.
- **Interim instruction or withdrawal needed?:** Do not describe the former six-step sequence as the current method after this change is released.

## 5. Implementation and verification

- **Pull requests:** [Method pathway](https://github.com/fit2grow-DataNinja/ai-enablement-method/pull/1) · [Lifecycle record and approval boundary](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle/pull/1) · [Portfolio diagram sync](https://github.com/fit2grow-DataNinja/ai-services-portfolio/pull/2)
- **Files/repositories changed:**  
  - `ai-enablement-method`: `README.md`, `REPOSITORY-MAP.md`, `repository-map.svg`  
  - `ai-governance-documentation-lifecycle`: `process/documentation-lifecycle-and-change-management.md`, `repository-processes/ai-enablement-method.md`, `registers/controlled-document-register.md`, this record  
  - `ai-services-portfolio`: `README.md`, `assets/ai-enablement-documentation-model.svg`
- **New version/status/source baseline:** No semantic method version assigned. Released method commit: `9899ae8e1479e2529280688031fa3acb4e44cc53`; lifecycle change commit: `4aa18bdd87c046505693e5c4a888375406dd8b3d`; portfolio sync commit: `f27f8be68510af98337b1bb15fbb7c23d84b6293`.
- **Review checks performed:** Check step labels and pilot boundary, confirm the larger-use-case pathway is not invented, align canonical and display diagrams, and review cross-repository links and dependency dispositions.
- **Independent review or documented self-review:** Owner authorization recorded; independent review not recorded.
- **Verification results:** Read back the released files on `main`. Confirmed the seven step labels and pilot boundary, absence of the former six-step sequence, explicit future status of the larger-use-case pathway and routing criteria, AI/agent approval gate, controlled-register link, and canonical/display SVG match. All three pull requests merged. No software test suite was run because this is documentation-only.
- **Affected owners notified:** Portfolio owner is the requester and decision owner; review branches and pull requests provide the review route.
- **Project reassessments/corrections completed or assigned:** None required for existing examples for the reasons above.

## 6. Closure and follow-up

- **Closure decision / date:** Closed on 14 December 2026 after the method, lifecycle, and portfolio pull requests were merged and the released baselines were recorded.
- **Unresolved actions, owner, due point:** None for this change. Developing the larger-use-case pathway and its routing criteria is separate future work, not a release blocker.
- **Next review trigger or date:** First application of the seven-step pathway; definition of the larger-use-case pathway; or a material feedback finding.
- **Related source records and local change logs:** Owner-provided workflow image and direction dated 14 December 2026; method local lifecycle guide; portfolio change-control process.
- **Lessons or process/template improvement proposal:** Record exact owner approval and scope for AI-assisted repository changes; future agent command and condition schemas remain separate planned work.

## Change history

| Date | Version/status | Summary | Reason/source/evidence | Author/reviewer |
|---|---|---|---|---|
| 14 December 2026 | Closed | Released seven-step pathway, pathway boundary, lifecycle approval rule, and portfolio diagram alignment | Owner direction, attached working-approach diagram, and PRs #1/#1/#2 across the three repositories | Portfolio owner |

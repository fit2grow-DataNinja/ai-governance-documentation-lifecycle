# Portfolio documentation lifecycle and change management

**Status:** Initial process; adapt and validate through use  
**Scope:** Reusable governance methods, templates, framework documentation, repository interfaces, and portfolio documentation across participating repositories. Project assessments and implementation evidence remain in their solution repositories.  
**Process owner:** Portfolio owner / maintainer; role assignments should be confirmed as the portfolio grows.

## Purpose

Keep controlled documentation accurate, traceable, and consistent as sources, recommendations, methods, templates, and applied experience change. The process covers identification, impact analysis, decision, implementation, review, release, and follow-up. Review depth is proportionate to impact.

## Established process basis

This is a portfolio-specific adaptation, not a verbatim adoption or certification claim.

- **ISO 10007:2017** provides configuration-management guidance covering planning, identification, change control, status accounting, and audit. [ISO/TC 176 overview](https://committee.iso.org/sites/tc176/home/projects/published/iso-10007-2017.html).
- **ITIL 4 Change Enablement** frames change around assessing risk, authorizing changes, and managing change schedules. [PeopleCert overview](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-4-practitioner-change-enablement-3794).
- **NIST SP 800-128** provides supporting concepts for baseline control and impact analysis, but is specifically focused on security configuration management for information systems. [NIST publication](https://csrc.nist.gov/pubs/sp/800/128/upd1/final).

The adaptation for this portfolio is: identify controlled items and dependencies; record triggers; analyze downstream impact before changing content; authorize proportionately; revise authoritative documents; verify fidelity, usability, links, and project impact; publish and update status. Git history preserves prior states but does not explain why a change was made.

## Roles

| Role | Responsibility |
|---|---|
| Portfolio process owner | Maintains this process, central register, cross-repository impact record, and unresolved portfolio decisions. |
| Repository content owner | Owns domain accuracy, local source review, local disposition, document updates, and repository status. |
| Reviewer | Checks material changes for accuracy, completeness, usability, and compatibility. A solo maintainer may self-review but must record that independent review did not occur. |
| Use-case owner / project maintainer | Decides whether a change affects active or completed project assessments and records any reassessment in the project repository. |

## AI-assisted and agent-performed repository changes

AI-generated recommendations and diffs are proposals. An AI assistant or agent must receive the portfolio owner's explicit prior approval before it modifies tracked repository files, creates or updates a branch, commits, opens a pull request, or publishes a change.

Approval must identify the repository, the affected file or path scope, and the action authorized. Approval to inspect sources or draft a proposal in chat is not write authorization. A bounded standing authorization or waiver of prior approval applies only when the portfolio owner explicitly states its scope and conditions. Record the approval or waiver in the change record. Stop and seek approval if the actual change exceeds the authorized scope.

Owner approval does not replace the required repository-owner, domain, legal, privacy, security, or reviewer checks. Approval to prepare or open a pull request does not by itself authorize merging or release unless the portfolio owner explicitly includes those actions.

## Lifecycle sequence

| Step | Activity | Required output |
|---|---|---|
| **1. Plan and identify** | Define scope, roles, decision rights, review depth, controlled document families, authoritative homes, and dependencies. | Register entries and repository-specific process links. |
| **2. Detect and capture** | Identify a trigger: law/framework/source revision, new guidance, changed recommendation, repository finding, applied-use feedback, defect, interface change, or scheduled review. | Change record with trigger, source/evidence, date, and topic. Substantive source analysis follows the owning repository’s source-record practice. |
| **3. Triage and classify** | Determine urgency, scope, and proportional review. Separate editorial fixes from changes to meaning, decision logic, evidence needs, interpretation, or downstream decisions. | Classification, rationale, owner, and reviewer in the record. |
| **4. Analyze impact** | Trace the change through inventories, matrices, methods, templates, completed assessments, overviews, repository maps, and portfolio claims. Mark each plausible dependency affected, not affected, or investigate, with a reason. | Completed impact table, including explicit no-change rationale. |
| **5. Decide and authorize** | Choose revise, correct, research, defer, no change, or retire/supersede. Set priority, owner, reviewer, target timing, interim instructions, and any required domain/legal review. | Recorded decision and authority. |
| **6. Revise and control** | Update authoritative files, preserve source/status distinctions, update versions/dates/baselines and links, and avoid copying authoritative content elsewhere. | Changed files and traceable commit/PR linked to the record. |
| **7. Verify** | Check source accuracy, coverage, internal consistency, usability, links, dependencies, and affected filled records. Ensure every plausible impact item has a disposition. | Review evidence and acceptance decision; follow-ups assigned. |
| **8. Release and communicate** | Publish the current baseline, update the register, notify affected maintainers/project owners, and identify any reader action or project reassessment. | Released baseline, register update, and notification/linked repositories. |
| **9. Monitor and improve** | Track unresolved actions and triggers. Periodically review whether the process and sub-processes still fit; capture lessons from actual change cases. | Updated status, next review date/trigger, improvement proposal, closure or follow-up. |

## Change classes and review depth

These are portfolio working categories, not classifications prescribed by the referenced standards.

| Class | Examples | Minimum handling |
|---|---|---|
| **Editorial** | Typo or formatting correction with no meaning change | Edit and proofread; record commit. Run broader impact analysis if meaning or destination changes. |
| **Routine maintenance** | Link/source metadata update; status check with no interpretation change | Verify source and dependent links; record no substantive impact where relevant. |
| **Material** | Legal/framework change; recommendation, applicability logic, evidence prompt, workflow, template, or interface change | Full record and dependency analysis, domain review, verification, release, and project reassessment decision. |
| **Urgent** | Materially misleading or unsafe documentation needs immediate containment | Flag or withdraw promptly, record interim direction, then complete expedited analysis, review, and traceability. |

## Impact questions

For each material change, examine:

1. What exact source text, version, status, or recommendation changed, and does it alter the current interpretation?
2. Do method steps, routing rules, applicability questions, selections, or decision logic change?
3. Do templates need different prompts, fields, sources, evidence, warnings, or conditional routes?
4. Are active/completed assessments still valid for their recorded scope and source snapshot? Is reassessment, correction, or notification needed?
5. Are repository responsibilities, links, terms, inputs/outputs, or feedback paths affected?
6. Are overviews, diagrams, service claims, README descriptions, or other public statements now inaccurate?

A source change does not automatically require every dependent document to change. Record the impact decision and reason for each plausible dependency.

## Release checks for material changes

Before release, confirm that:

- authoritative source/evidence and its version/status/date are recorded;
- source statements and repository interpretation remain distinguishable;
- each plausible dependent item has a disposition;
- affected documents identify baseline/version and review date where appropriate;
- links resolve and point to authoritative homes;
- templates remain usable and conditional routes are clear;
- affected project records are reassessed, explicitly not affected with rationale, or assigned to an owner;
- decision, reviewer (or self-review), release reference, and unresolved follow-up are recorded.

## Review triggers and cadence

Trigger an unscheduled review for material source/recommendation changes, significant errors, applied-use findings, or repository-interface changes. Set periodic review intervals in the register according to volatility and impact. The cadence remains a portfolio decision; record it rather than assuming it.

## Repository boundaries

This repository owns the shared lifecycle, central register, change-record template, and repository application guides. Each repository remains authoritative for its domain content. Source records stay beside the analysis they support; project records and implementation evidence stay in the solution repository. The AI Enablement Method remains the authority for its use-case pathways. Its repository map and diagram stay in the method repository; changes to them follow the applicable repository guide and the approval boundary above.

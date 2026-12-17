# Portfolio controlled-document register

**Status:** Initial inventory; completeness and role assignments require owner confirmation  
**Purpose:** Identify authoritative documentation and dependencies so a material change can be traced across repositories.

This is the portfolio-level configuration-status view, not a duplicate of local source registers, project records, or repository change logs. Repository owners remain responsible for confirming entries and keeping local details current.

## Initial repository inventory

| Repository | Authoritative content | Local process or baseline | Portfolio impact routes |
|---|---|---|---|
| [AI Governance Frameworks](https://github.com/fit2grow-DataNinja/ai-governance-frameworks) | Framework notes, source register/records, matrices, intake, assessments, overviews | [Documentation standards](https://github.com/fit2grow-DataNinja/ai-governance-frameworks/blob/main/governance/documentation-standards.md); [NIST documentation approach](https://github.com/fit2grow-DataNinja/ai-governance-frameworks/blob/main/working-documents/development-methods/nist-ai-rmf-documentation-development-approach.md) | AI Enablement Method; project assessments; portfolio summaries |
| [AI Organizational Readiness](https://github.com/fit2grow-DataNinja/ai-organizational-readiness) | Reusable readiness dimensions, criteria, evidence guidance | README; maturity explicitly under development | AI Enablement Method; applied readiness assessments; portfolio summaries |
| [AI Enablement Method](https://github.com/fit2grow-DataNinja/ai-enablement-method) | Use-case pathways, decision logic, templates, interfaces, feedback rules | [Repository map](https://github.com/fit2grow-DataNinja/ai-enablement-method/blob/main/REPOSITORY-MAP.md); README | Governance; readiness; applied solutions; portfolio |
| [AI Services Portfolio](https://github.com/fit2grow-DataNinja/ai-services-portfolio) | Portfolio narrative, comparisons, links, public-facing claims | README and linked portfolio documents | All authoritative repositories; applied records; display copy of canonical flowchart |
| [S02 CRM Data Quality Auditor](https://github.com/fit2grow-DataNinja/s02-crm-data-quality-auditor) | Implementation, project assessments, decisions, tests, evidence, limitations, status | README and project documentation | Method, Governance Frameworks, AI Services Portfolio |
| [AI Governance Documentation Lifecycle](https://github.com/fit2grow-DataNinja/ai-governance-documentation-lifecycle) | Central lifecycle process, register, change record, local application guides | This repository | All participating repositories |

This initial list reflects repositories inspected for setup and is not yet a complete inventory. Add other active repositories, including the skills-based S02 variant, when confirming portfolio scope.

## Controlled item records

Add one row per item or document family that needs separate impact tracking. Initial records cover central lifecycle items plus the AI Enablement Method family directly affected by CHG-2026-001 and CHG-2026-002; the broader portfolio inventory remains incomplete.

| Item ID | Item / family | Authoritative path | Status / baseline | Dependencies | Review trigger / interval | Last checked |
|---|---|---|---|---|---|---|
| DOC-LC-001 | Portfolio lifecycle and change management | process/documentation-lifecycle-and-change-management.md | Initial process | All registered repositories | First material change; topology change; periodic review | 11 December 2026 |
| DOC-LC-002 | Controlled-document register | registers/controlled-document-register.md | Initial inventory | All registered repositories | New/retired repo; ownership/interface change | 11 December 2026 |
| DOC-LC-003 | Document change-record template | templates/document-change-record.template.md | Initial template | Material change records | First use; process change | 11 December 2026 |
| DOC-LC-004 | NIST AI RMF review and change log | repository-processes/nist-ai-rmf/review-log.md | Ongoing log; initial baseline entry imported | NIST inventory, matrix, assessment record, method, and affected portfolio records | Substantive NIST source/recommendation change; applied-use finding; periodic review | 11 December 2026 |
| DOC-MTH-001 | AI Enablement Method pathways and repository map | [README.md](https://github.com/fit2grow-DataNinja/ai-enablement-method/blob/main/README.md); [REPOSITORY-MAP.md](https://github.com/fit2grow-DataNinja/ai-enablement-method/blob/main/REPOSITORY-MAP.md); [AI Implementation Lifecycle](https://github.com/fit2grow-DataNinja/ai-enablement-method/blob/main/pathways/ai-implementation-lifecycle.md); [lifecycle-to-use-case mapping](https://github.com/fit2grow-DataNinja/ai-enablement-method/blob/main/pathways/lifecycle-connected-to-use-cases.md) | Released seven-step scoped-task/early-pilot pathway at 9899ae8e1479e2529280688031fa3acb4e44cc53; proposed eight-step AI Implementation Lifecycle and mapping released in commit 0a2715124530687f85682e28356b29660898d30d. The new pathway remains unvalidated; formal selection criteria are not defined. See [CHG-2026-001](../change-records/CHG-2026-001-ai-enablement-pathway.md) and [CHG-2026-002](../change-records/CHG-2026-002-ai-implementation-lifecycle.md). | Governance and readiness inputs; applied-use records; AI Services Portfolio diagram copy | Pathway, scope, decision logic, or interface change; supported applied-use lesson | 17 December 2026 |

## Maintenance

For each material change, update or link the item rows affected. Record the local version/status and source snapshot where the owning repository requires them. Link the change record to the GitHub commit or pull request. Preserve historical assessment baselines: a later source update does not silently rewrite an earlier record; decide whether reassessment or correction is needed.

# NIST AI RMF review and maintenance

**Status:** Initial NIST-specific process section  
**Content authority:** NIST AI RMF source analysis and reusable NIST application materials remain in [AI Governance Frameworks](https://github.com/fit2grow-DataNinja/ai-governance-frameworks). The central portfolio change process governs cross-repository impact tracking.

## Purpose

This section maintains NIST-specific review history for the portfolio’s NIST materials. It complements, rather than duplicates, the central change-control process:

- The [ongoing NIST review and change log](review-log.md) is a concise chronological index of substantive NIST review events, decisions, and affected materials.
- The [portfolio change-record template](../../templates/document-change-record.template.md) captures detailed impact analysis for material changes, especially those spanning repositories.
- NIST source records and the authoritative NIST content remain in [AI Governance Frameworks](https://github.com/fit2grow-DataNinja/ai-governance-frameworks).
- GitHub commit or pull-request history records the implemented file revisions.

## NIST-specific review sequence

For a substantive NIST source update, new or revised profile, Playbook update, applied-use finding, or periodic source review:

1. Record the source, version/status, and review date in the AI Governance Frameworks source workflow when that source is examined in depth.
2. Identify NIST materials that may be affected: Core inventory, application matrix, assessment record, NIST development method, examples/research, and completed assessments.
3. Record an explicit disposition for plausible impacts: revise, investigate, defer, or no change, with a brief rationale.
4. Open a central change record for material changes requiring detailed analysis across documents/repositories; link it rather than repeating the analysis in the NIST log.
5. Update the NIST log with the review outcome, affected materials, decision, and links to source records, change records, commits/PRs, or reassessments.
6. Implement and verify the agreed changes in the authoritative content repository. Retain the source version used by existing assessments; separately decide whether reassessment is needed.

Record meaningful reviews, including a no-change conclusion. Routine editorial edits need not receive a NIST log entry unless they affect meaning, coverage, or another repository.

## Ownership and review

The portfolio process owner maintains this log and central cross-repository links. The AI Governance Frameworks content owner remains responsible for NIST source interpretation and the correctness of that repository’s materials. Record when a reviewer is the same person as the author; do not imply independent review.

Review this local process after the first subsequent NIST source change and when the NIST material or repository boundaries change.

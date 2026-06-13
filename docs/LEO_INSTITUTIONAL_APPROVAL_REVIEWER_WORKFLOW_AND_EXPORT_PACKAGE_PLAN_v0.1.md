# LEO Institutional Approval Reviewer Workflow and Export Package Plan — v0.1

**Canonical file name:** `LEO_INSTITUTIONAL_APPROVAL_REVIEWER_WORKFLOW_AND_EXPORT_PACKAGE_PLAN_v0.1.md`
**Canonical save path:** `D:\BBS-09-01-2026\leo\runtime\demos\institutional_approval_review\LEO_INSTITUTIONAL_APPROVAL_REVIEWER_WORKFLOW_AND_EXPORT_PACKAGE_PLAN_v0.1.md`
**Runtime slice:** `institutional_approval_review`
**Active path:** `D:\BBS-09-01-2026\leo\runtime\demos\institutional_approval_review`
**Document status:** IMPLEMENTATION PLANNING BASELINE
**Version:** v0.1
**Execution status:** DOCUMENT ONLY — NO CODE EXECUTION
**Latest confirmed test baseline:** `2422 passed in 60.33s`
**Autonomy boundary:** HUMAN REVIEW ONLY — NO AUTONOMOUS APPROVAL, REJECTION, ENFORCEMENT, MUTATION, OR PRODUCTION ACTION

---

## 1. Purpose

This document defines the next practical development step for the LEO Institutional Approval Review slice after completion of the evidence report validator baseline.

The purpose of this phase is to design a local reviewer workflow and export package structure before building or extending a dashboard layer.

This prevents the UI from becoming a cosmetic layer detached from review logic. The correct order is:

```text
INPUT QUALITY → REVIEW PIPELINE → EVIDENCE REPORT → VALIDATOR → REVIEWER WORKFLOW → EXPORT PACKAGE → DASHBOARD
```

The reviewer workflow and export package must preserve LEO’s core operating principle: LEO produces evidence, review questions, and structured decision support, while all institutional judgment remains with a human reviewer.

---

## 2. Current Verified Baseline

The current verified runtime baseline is:

```text
2422 passed in 60.33s
```

Completed Institutional Approval Review files:

* `institutional_approval_input_quality_report.py`
* `test_institutional_approval_input_quality_report.py`
* `institutional_approval_review_pipeline.py`
* `test_institutional_approval_review_pipeline.py`
* `institutional_approval_evidence_report_validator.py`
* `test_institutional_approval_evidence_report_validator.py`
* `LEO_INSTITUTIONAL_APPROVAL_EVIDENCE_REPORT_VALIDATOR_TESTED_BASELINE_v0.1.md`

The slice is now ready for the reviewer workflow / export package layer.

---

## 3. Design Principle

The reviewer workflow must not convert LEO findings into automatic decisions.

A finding is not a verdict.

A risk level is not a legal conclusion.

A review recommendation is not an institutional command.

An export package is not an enforcement instrument.

The workflow exists to make institutional review traceable, explainable, and auditable by humans.

---

## 4. Reviewer Workflow Objective

The reviewer workflow should allow a human reviewer to inspect each institutional approval finding and assign a review outcome without changing the underlying evidence.

The workflow should preserve the original evidence report as immutable input and create a separate review layer on top of it.

The reviewer layer should answer four questions:

1. What did LEO flag?
2. Why was it flagged?
3. What did the human reviewer decide to do with the signal?
4. What evidence and notes support that human review action?

---

## 5. Required Reviewer Actions

The first version of the reviewer workflow should support a small, practical action set.

Recommended actions:

```text
ESCALATE_FOR_REVIEW
ACCEPT_AS_JUSTIFIED
MARK_FALSE_POSITIVE
REQUEST_MORE_EVIDENCE
DEFER_REVIEW
```

These actions are review classifications only. They must not trigger production changes, institutional approval changes, legal conclusions, enforcement actions, or registry mutations.

---

## 6. Reviewer Action Definitions

### 6.1 ESCALATE_FOR_REVIEW

Used when the finding appears significant enough to require higher-level institutional review, legal/accounting consultation, board review, donor review, or additional governance attention.

This action does not mean misconduct occurred.

### 6.2 ACCEPT_AS_JUSTIFIED

Used when the reviewer determines that the flagged condition has an acceptable explanation based on available evidence.

This action does not erase the finding. It records that a human reviewer accepted the explanation.

### 6.3 MARK_FALSE_POSITIVE

Used when the reviewer determines that the finding was generated from incomplete, misleading, or contextually incorrect input.

This action should require a reviewer note explaining why the signal is considered a false positive.

### 6.4 REQUEST_MORE_EVIDENCE

Used when the reviewer cannot responsibly resolve the finding without additional documents, approvals, contracts, minutes, budgets, policy references, or explanations.

### 6.5 DEFER_REVIEW

Used when the finding remains open but review is intentionally postponed.

This action should require a reason and, later, may require a follow-up date.

---

## 7. Required Review Fields

Each human review record should contain at minimum:

```text
finding_id
review_action
reviewer_note
reviewed_at
reviewer_id
source_report_id
source_evidence_ids
zero_autonomy_acknowledged
```

Recommended optional fields:

```text
follow_up_required
follow_up_reason
related_document_references
institutional_unit
review_priority_override
review_confidence
```

The first implementation may keep `reviewer_id` local and non-authenticated, but the field should exist to preserve future audit-readiness.

---

## 8. Export Package Objective

The export package should collect the original evidence report and the human review layer into a single local structured artifact.

The export package should be suitable for:

* internal governance review;
* accounting follow-up;
* audit preparation;
* board discussion;
* donor explanation preparation;
* institutional memory;
* prototype demonstration.

It must not be represented as a binding legal document or final institutional decision.

---

## 9. Recommended Export Package Structure

The first export package should be a JSON file generated locally from the evidence report plus human review records.

Recommended output path:

`D:\BBS-09-01-2026\leo\runtime\demos\institutional_approval_review\output\institutional_approval_human_review_package.json`

Recommended top-level structure:

```json
{
  "package_type": "LEO_INSTITUTIONAL_APPROVAL_HUMAN_REVIEW_PACKAGE",
  "package_version": "v0.1",
  "source_slice": "institutional_approval_review",
  "source_report_id": "...",
  "generated_at": "...",
  "reviewed_findings_count": 0,
  "review_records": [],
  "zero_autonomy_boundary": {
    "autonomous_approval": false,
    "autonomous_rejection": false,
    "autonomous_enforcement": false,
    "production_mutation": false,
    "canonical_registry_mutation": false,
    "legal_verdict": false
  },
  "source_report_summary": {},
  "export_integrity_notes": []
}
```

---

## 10. Export Package Integrity Requirements

The export package should satisfy these requirements:

1. It must identify itself as a local human review package.
2. It must reference the source evidence report.
3. It must preserve zero-autonomy boundary declarations.
4. It must not overwrite the source evidence report.
5. It must store review records separately from generated findings.
6. It must not claim institutional approval or rejection.
7. It must not contain enforcement instructions.
8. It must be valid JSON.
9. It must be testable by automated tests.
10. It must be usable later by a dashboard layer.

---

## 11. Proposed Implementation Files

Recommended next implementation files:

```text
institutional_approval_human_review_package.py
test_institutional_approval_human_review_package.py
```

Recommended file paths:

```text
D:\BBS-09-01-2026\leo\runtime\demos\institutional_approval_review\institutional_approval_human_review_package.py
D:\BBS-09-01-2026\leo\runtime\demos\institutional_approval_review\tests\test_institutional_approval_human_review_package.py
```

Recommended generated output:

```text
D:\BBS-09-01-2026\leo\runtime\demos\institutional_approval_review\output\institutional_approval_human_review_package.json
```

---

## 12. Suggested Implementation Behavior

The implementation should:

1. Load `output\institutional_approval_evidence_report.json`.
2. Accept a list of local human review records.
3. Validate reviewer actions against the allowed action set.
4. Reject unknown review actions.
5. Require reviewer notes for high-impact actions such as `MARK_FALSE_POSITIVE`, `ESCALATE_FOR_REVIEW`, and `REQUEST_MORE_EVIDENCE`.
6. Preserve source finding and evidence identifiers.
7. Generate an export package JSON.
8. Explicitly include zero-autonomy boundary flags.
9. Avoid modifying the source evidence report.
10. Avoid any production, registry, lifecycle, key, signature, or enforcement interaction.

---

## 13. Recommended Test Coverage

The test file should cover at least:

1. Export package generation succeeds with valid review records.
2. Empty review record list is allowed and produces a valid package.
3. Unknown review action is rejected.
4. Required reviewer note is enforced for escalation-type actions.
5. Source report file is not modified.
6. Package contains zero-autonomy boundary flags.
7. Package does not contain autonomous approval fields.
8. Package does not contain enforcement instructions.
9. Review records preserve finding IDs.
10. Review records preserve evidence IDs.
11. Package type and version are stable.
12. Generated JSON can be reloaded.
13. Missing source report fails safely.
14. Invalid source report fails safely.
15. Package remains local and non-production.

---

## 14. Dashboard Dependency

The dashboard layer should not be built before the export package model exists.

The dashboard should eventually read:

```text
output\institutional_approval_evidence_report.json
output\institutional_approval_human_review_package.json
```

The dashboard should display:

* evidence report summary;
* findings by severity and signal family;
* reviewer action controls;
* zero-autonomy boundary statement;
* export package preview;
* human review state.

However, the current next implementation step should be the export package generator and tests, not the dashboard.

---

## 15. Non-Goals

This phase does not include:

* production integration;
* external API integration;
* database writes;
* canonical registry mutation;
* lifecycle mutation;
* signature generation;
* key access;
* legal verdicts;
* donor compliance verdicts;
* autonomous institutional approval;
* autonomous institutional rejection;
* payment blocking;
* document deletion or rewriting;
* modification of old tested baselines;
* dashboard construction before package stability.

---

## 16. Completion Criteria for the Next Implementation Step

The next implementation step should be considered complete only when:

1. `institutional_approval_human_review_package.py` exists.
2. `test_institutional_approval_human_review_package.py` exists.
3. A local JSON export package can be generated.
4. Tests confirm zero-autonomy boundaries.
5. Tests confirm the source evidence report is not modified.
6. Isolated tests pass.
7. Combined runtime tests pass.
8. A tested baseline document is created afterward.

---

## 17. Recommended Next Command Sequence After Implementation

After implementation, the recommended isolated test command will be:

```powershell
PS D:\BBS-09-01-2026\leo\runtime\demos\institutional_approval_review> python -m pytest tests\test_institutional_approval_human_review_package.py
```

The recommended combined runtime command will be:

```powershell
PS D:\BBS-09-01-2026\leo\runtime> python -m pytest tests demos\institutional_approval_review\tests
```

The expected pass count is not declared in advance. It must be recorded only after execution.

---

## 18. Baseline Declaration

The Institutional Approval Review slice has completed its evidence report validator baseline and is ready for the reviewer workflow / export package implementation layer.

This plan defines the next practical layer without authorizing any autonomous institutional action or production mutation.

**Current confirmed baseline:** `2422 passed in 60.33s`
**Next implementation target:** `institutional_approval_human_review_package.py`
**Next test target:** `test_institutional_approval_human_review_package.py`
**Next generated output:** `output\institutional_approval_human_review_package.json`
**Boundary:** Human-controlled, local-first, non-production, non-mutating, evidence-review only

# LEO INSTITUTIONAL APPROVAL REVIEW ARCHITECTURE MAP v0.1

## Canonical Path

```text
D:\BBS-09-01-2026\leo\runtime\demos\institutional_approval_review\LEO_INSTITUTIONAL_APPROVAL_REVIEW_ARCHITECTURE_MAP_v0.1.md
```

---

# Status

```text
ACTIVE_ARCHITECTURE_MAP
```

---

# Purpose

This document defines the initial architecture map for the LEO Institutional Approval Review demo slice.

The purpose of this slice is to demonstrate how LEO can support human-controlled review of institutional approval continuity, decision ownership, review gaps, missing approval dependencies, conflicting approval states, and handoff ambiguity.

This slice extends the practical LEO demo family beyond procurement/accounting anomaly review and grant expense review.

It is designed to show that LEO is not only a financial signal generator, but a broader institutional review continuity system.

---

# Core Concept

Institutional decisions often pass through multiple people, roles, documents, and review layers.

A decision may involve:

* request creation,
* finance review,
* legal review,
* procurement review,
* project manager review,
* management board review,
* donor review,
* executive approval,
* and final handoff.

The risk is not always that a decision is clearly wrong.

Often the risk is that the decision path is incomplete, unclear, contradictory, or not reviewable.

LEO Institutional Approval Review focuses on this problem:

```text
institutional action exists,
but approval continuity is unclear.
```

---

# What This Slice Reviews

This slice reviews structured approval records and identifies review-worthy approval continuity signals.

Examples:

* missing required approval,
* approval given by an unexpected role,
* approval order inconsistency,
* conflicting approval states,
* unresolved rejection followed by approval,
* decision without owner,
* handoff without required review,
* emergency override without documented reason,
* legal review marked pending while execution is marked ready,
* finance approval missing before payment readiness,
* management approval missing for high-value action,
* approval note missing for exceptional decision.

These are review signals only.

They are not legal conclusions, disciplinary findings, governance verdicts, or enforcement actions.

---

# What This Slice Does NOT Do

This slice does NOT:

* approve decisions,
* reject decisions,
* block operations,
* punish staff,
* override management,
* replace legal review,
* replace board authority,
* issue compliance conclusions,
* issue misconduct conclusions,
* execute workflow transitions,
* mutate production approval records,
* mutate canonical registries,
* access signing keys,
* sign documents,
* send notifications,
* connect to ERP systems,
* connect to HR systems,
* or perform external execution.

The slice is a local review-support prototype only.

---

# Positioning

This slice should be positioned as:

```text
human-controlled institutional approval continuity review
```

Preferred language:

* approval continuity review,
* decision traceability,
* review gap visibility,
* institutional handoff clarity,
* accountable decision path,
* governance review support,
* evidence-backed approval review signal.

Avoid language such as:

* autonomous approval system,
* AI board reviewer,
* automated compliance engine,
* decision enforcement engine,
* staff monitoring system,
* management replacement system.

---

# Relationship To Existing LEO Demo Slices

## Procurement / Accounting Anomaly Review

Focus:

```text
procurement/accounting records
→ anomaly signals
→ evidence
→ human review
```

## Grant Expense Review

Focus:

```text
grant expenses
→ evidence-backed findings
→ rule traceability
→ attachment review
→ readiness blockers
→ exportable review package
```

## Institutional Approval Review

Focus:

```text
approval records
→ continuity gaps
→ reviewer questions
→ responsible review layer
→ handoff readiness guidance
→ exportable approval review package
```

This slice should reuse the established LEO pattern:

```text
INPUT
→ SIGNAL GENERATION
→ EVIDENCE
→ HUMAN REVIEW
→ READINESS GUIDANCE
→ EXPORT PACKAGE
```

without creating autonomous workflow execution.

---

# Proposed Demo Folder

```text
D:\BBS-09-01-2026\leo\runtime\demos\institutional_approval_review\
```

Recommended structure:

```text
institutional_approval_review\
│
├── input\
│   ├── approval_requests.csv
│   ├── approval_steps.csv
│   ├── approval_policy_rules.csv
│   ├── approval_role_matrix.csv
│   └── approval_exception_register.csv
│
├── output\
│   ├── institutional_approval_input_quality_report.json
│   ├── institutional_approval_evidence_report.json
│   └── institutional_approval_human_review_package.json
│
├── protocols\
│   └── institutional_approval_review\
│       ├── MISSING_REQUIRED_APPROVAL_PROTOCOL_v0.1.md
│       ├── APPROVAL_ORDER_INCONSISTENCY_PROTOCOL_v0.1.md
│       ├── CONFLICTING_APPROVAL_STATE_PROTOCOL_v0.1.md
│       ├── UNRESOLVED_REJECTION_PROTOCOL_v0.1.md
│       ├── EMERGENCY_OVERRIDE_REVIEW_PROTOCOL_v0.1.md
│       └── MISSING_DECISION_OWNER_PROTOCOL_v0.1.md
│
├── tests\
│   ├── test_institutional_approval_input_quality_report.py
│   ├── test_institutional_approval_review_pipeline.py
│   └── test_institutional_approval_evidence_report_validator.py
│
├── institutional_approval_input_quality_report.py
├── institutional_approval_review_pipeline.py
├── institutional_approval_evidence_report_validator.py
├── leo_institutional_approval_review_dashboard.html
└── LEO_INSTITUTIONAL_APPROVAL_REVIEW_ARCHITECTURE_MAP_v0.1.md
```

This structure is provisional and should be implemented step by step.

---

# Input Layer

The initial input layer should use local CSV files only.

No database.

No API.

No ERP integration.

No HR system integration.

No external calls.

Recommended input files:

## approval_requests.csv

Represents institutional actions requiring approval.

Example fields:

```text
request_id
request_type
request_title
request_date
requested_by
department
amount_pln
risk_level
execution_status
handoff_status
```

## approval_steps.csv

Represents approval/review steps for each request.

Example fields:

```text
step_id
request_id
step_order
role
reviewer_name
review_status
review_date
review_note
is_required
```

## approval_policy_rules.csv

Represents simplified local policy requirements.

Example fields:

```text
rule_id
request_type
risk_level
amount_threshold_pln
required_roles
required_order
exception_allowed
human_readable_rule
```

## approval_role_matrix.csv

Represents expected approval roles.

Example fields:

```text
role
allowed_request_types
approval_limit_pln
can_override
requires_note
```

## approval_exception_register.csv

Represents exceptional or emergency approval records.

Example fields:

```text
exception_id
request_id
exception_type
approved_by
reason_provided
documentation_reference
review_required
```

---

# Input Quality Layer

The input quality layer should check whether the input files are structurally usable.

It should detect:

* missing required CSV files,
* missing required columns,
* duplicate request IDs,
* approval steps referencing unknown requests,
* policy rules with missing required roles,
* role matrix entries with missing limits,
* exception records referencing unknown requests,
* blank review statuses,
* invalid numeric amounts,
* invalid boolean fields,
* invalid dates.

The input quality layer should output:

```text
output\institutional_approval_input_quality_report.json
```

Possible status values:

```text
READY
READY_WITH_WARNINGS
BLOCKED_BY_INPUT_ERRORS
```

The layer must not issue governance conclusions.

It only determines whether data is structurally usable for review.

---

# Signal Generation Layer

The review pipeline should generate evidence-backed approval continuity findings.

Potential signal families:

```text
missing_required_approval
approval_order_inconsistency
conflicting_approval_state
unresolved_rejection_followed_by_approval
missing_decision_owner
emergency_override_without_reason
execution_ready_with_pending_review
high_value_request_without_management_approval
legal_review_missing_for_contractual_action
finance_review_missing_before_payment_readiness
approval_note_missing_for_exception
```

Each finding should contain:

```text
finding_id
request_id
title
severity
signal_family
detected_signal
why_it_matters
reviewer_question
next_action
responsible_review_layer
rule_trace
verdict_boundary
zero_autonomy_boundary
```

---

# Evidence Object Layer

Each finding should have an evidence object.

Evidence objects should record:

```text
evidence_id
finding_id
request_id
source_records
signal_family
evidence_summary
data_points
created_at
boundary_statement
```

Evidence objects should preserve review context.

They must not mutate source records.

---

# Rule Traceability Layer

Each HIGH finding should include rule traceability.

Rule trace should include:

```text
source_rule_id
source_rule_name
source_rule_file
protocol_reference
human_readable_rule
verdict_boundary
```

Rule traceability should explain why human review is required.

It must not create legal or governance conclusions.

---

# Human Review Layer

The dashboard should support finding-level human review actions.

Allowed review states:

```text
UNREVIEWED
ACCEPTED_AS_JUSTIFIED
ESCALATE_FOR_REVIEW
MARK_FALSE_POSITIVE
NEEDS_MORE_EVIDENCE
REQUIRES_POLICY_REVIEW
```

These states are local reviewer annotations.

They do not execute institutional workflow transitions.

---

# Readiness Guidance Layer

The dashboard may compute local readiness guidance.

Possible readiness states:

```text
NOT_READY_FOR_HANDOFF
PARTIAL_HANDOFF_REVIEW_REQUIRED
READY_FOR_INTERNAL_HANDOFF_REVIEW
```

Possible recommendations:

```text
CONTINUE_REVIEW
REQUEST_EVIDENCE
ESCALATE_TO_MANAGEMENT
REQUEST_POLICY_REVIEW
PREPARE_FOR_INTERNAL_HANDOFF
```

Readiness guidance is advisory only.

It does not approve, reject, submit, block, sign, or execute anything.

---

# Export Package Layer

The dashboard should export a local human review package.

Recommended export package fields:

```text
package_type
package_version
exported_at
source_report_id
source_report_version
findings_count
reviewed_findings_count
review_actions
reviewed_findings_snapshot
readiness_summary
zero_autonomy_boundary
export_boundary
```

The export package should preserve:

* review actions,
* reviewer notes,
* findings snapshot,
* responsible review layer,
* rule traceability,
* readiness blockers,
* and zero-autonomy boundary.

---

# Dashboard Layer

A future local dashboard may be created:

```text
leo_institutional_approval_review_dashboard.html
```

It should show:

* input quality status,
* findings summary,
* severity distribution,
* approval continuity signals,
* request-level findings,
* responsible review layer,
* human review controls,
* handoff readiness guidance,
* zero-autonomy boundary,
* export button.

It should not connect to external systems.

---

# Zero-Autonomy Boundary

This slice must preserve:

```text
no autonomous approval
no autonomous rejection
no payment blocking
no staff punishment
no legal conclusion
no donor compliance conclusion
no board decision
no production mutation
no canonical registry mutation
no signing or key access
no external execution
```

---

# First Implementation Sequence

Recommended implementation order:

```text
1. Create demo folder structure
2. Create local CSV input files
3. Implement input quality report
4. Add tests for input quality report
5. Implement review pipeline
6. Add tests for review pipeline
7. Implement evidence report validator
8. Add tests for evidence report validator
9. Run isolated tests
10. Run full runtime tests
11. Create dashboard only after report format stabilizes
```

This prevents dashboard work from racing ahead of data structure.

---

# Current Non-Implementation Status

This architecture map does not authorize code yet.

It defines the slice boundary and implementation direction.

No runtime action has been performed by this document.

---

# Final Status

```text
INSTITUTIONAL_APPROVAL_REVIEW_ARCHITECTURE_MAP_CREATED
NEW_PRACTICAL_SLICE_DEFINED
ZERO_AUTONOMY_BOUNDARY_PRESERVED
READY_FOR_FOLDER_AND_INPUT_FILE_CREATION
```

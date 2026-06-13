# LEO Institutional Approval Review Demo

Public evaluation package for the LEO institutional approval review runtime demonstration.

## Purpose

This repository demonstrates a review-oriented institutional approval workflow.

The demo is designed to support human review of approval requests, approval steps, policy rules, role mappings, exceptions, and generated evidence objects.

LEO does not make approval decisions, rejection decisions, legal conclusions, donor compliance verdicts, or enforcement actions.

## Runtime Boundary

This demo operates under the following constraints:

* Human review required
* No autonomous approval
* No autonomous rejection
* No autonomous enforcement
* No production mutation
* No payment blocking
* No legal verdicts
* No donor compliance verdicts
* Evidence preservation required
* Provenance preservation required

## What This Demo Shows

The demo verifies that LEO can:

* load institutional approval input records;
* validate input readiness;
* generate review findings;
* preserve evidence objects;
* validate the generated evidence report;
* produce a human review package;
* expose a static dashboard for reviewer walkthrough.

## Repository Structure

```text
input/
  approval_requests.csv
  approval_steps.csv
  approval_policy_rules.csv
  approval_role_matrix.csv
  approval_exception_register.csv

output/
  institutional_approval_input_quality_report.json
  institutional_approval_evidence_report.json
  institutional_approval_evidence_report_validation.json
  institutional_approval_human_review_package.json

tests/
  test_institutional_approval_input_quality_report.py
  test_institutional_approval_review_pipeline.py
  test_institutional_approval_evidence_report_validator.py
  test_institutional_approval_human_review_package.py

docs/
  LEO_INSTITUTIONAL_APPROVAL_REVIEW_ARCHITECTURE_MAP_v0.1.md
  LEO_INSTITUTIONAL_APPROVAL_INPUT_QUALITY_TESTED_BASELINE_v0.1.md
  LEO_INSTITUTIONAL_APPROVAL_REVIEW_PIPELINE_TESTED_BASELINE_v0.1.md
  LEO_INSTITUTIONAL_APPROVAL_EVIDENCE_REPORT_VALIDATOR_TESTED_BASELINE_v0.1.md
  LEO_INSTITUTIONAL_APPROVAL_REVIEWER_WORKFLOW_AND_EXPORT_PACKAGE_PLAN_v0.1.md
  LEO_INSTITUTIONAL_APPROVAL_HUMAN_REVIEW_PACKAGE_TESTED_BASELINE_v0.1.md
  LEO_INSTITUTIONAL_APPROVAL_DASHBOARD_MANUAL_VALIDATION_CHECKLIST_v0.1.md
  LEO_INSTITUTIONAL_APPROVAL_REVIEW_PACKAGE_ROUNDTRIP_VALIDATED_BASELINE_v0.1.md
```

## Verified Runtime Status

Latest staging verification:

```text
Tests:
82 passed

Input quality:
READY
0 errors
0 warnings

Pipeline:
33 findings
33 evidence objects
21 high / critical review signals
0 autonomous actions

Validator:
VALID
0 errors
0 warnings

Human review package:
generated
zero-autonomy boundary confirmed
```

## Run Tests

```bash
pytest
```

Expected result:

```text
82 passed
```

## Run the Demo Pipeline

```bash
python institutional_approval_input_quality_report.py
python institutional_approval_review_pipeline.py
python institutional_approval_evidence_report_validator.py
python institutional_approval_human_review_package.py
```

## Dashboard

Open:

```text
leo_institutional_approval_dashboard.html
```

The dashboard is a static reviewer-facing walkthrough artifact. It should be reviewed together with the JSON evidence report and the human review package.

## Main Outputs

```text
output/institutional_approval_input_quality_report.json
output/institutional_approval_evidence_report.json
output/institutional_approval_evidence_report_validation.json
output/institutional_approval_human_review_package.json
```

## Human Review Boundary

The generated human review package explicitly preserves the zero-autonomy boundary:

```json
{
  "autonomous_approval": false,
  "autonomous_enforcement": false,
  "autonomous_rejection": false,
  "canonical_registry_mutation": false,
  "donor_compliance_verdict": false,
  "legal_verdict": false,
  "payment_blocking": false,
  "production_mutation": false
}
```

## Evaluation Notes

This repository is intended for controlled public evaluation.

Reviewers should interpret findings as review signals, not as determinations of misconduct, fraud, legal breach, or compliance failure.

All findings require human review.

## License / Use

This public evaluation package is provided for demonstration and review purposes.

# ONEX lab: module evaluation

## Purpose and scope

Evaluate how a unified cybersecurity-management platform connects asset information, threats, controls and remediation. Use an isolated, authorized lab; do not test external systems or run intrusive connectors without explicit authorization and scope.

## Evaluation matrix

| Module | Workflow under evaluation | Evidence required for a defensible result |
| --- | --- | --- |
| Asset Management | Inventory, ownership, criticality, BIA and control associations | Asset record, association review, before/after worklist |
| Threat Management (CTI) | Feed and intelligence retrieval, reference-data review | Feed status and dated retrieval evidence; distinguish successful feeds from failures |
| Governance | Responsibility, governance indicators, risk and ownership | Governance records and accountable roles; review unpopulated registers |
| NIST SP 800-53 Controls | Import reference catalogue, map controls and track implementation status | Import log, catalogue count, mapping and implementation evidence |
| Compliance | Review audit findings, evidence, remediation and POA&M | Audit record, action status and independent implementation verification |
| Pentesting | Scope an authorized lab assessment and record defensive review findings | Rules of engagement, documented method, evidence and findings register |
| Vulnerability Management | Import trusted reference CVEs, link findings and prioritize remediation | Import log, appropriate asset match, severity source and remediation verification |

## Supporting workflows

- Tenant administration and least-privilege role assignment.
- SOC incident tracking using explicitly simulated incidents.
- Database backup integrity checking and separate restoration testing.

## Interpretation

- A control catalogue entry is not an implemented control.
- A zero-finding dashboard is not proof of a secure system.
- A manual assessment is not proof of successful exploitation.
- A CVE import does not prove that an asset is affected.
- A successful database integrity check is not a restore test.
- Simulated response durations must not be reported as real operational MTTR.

## Evidence handling

This public repository documents the workflow and evaluation criteria only. Original assessment results, raw vendor reports, screenshots and database snapshots remain private pending an authorized review of their release. Never commit secrets, personally identifiable information, internal addresses, session data or unredacted assessment outputs.

## Attribution

The application and its underlying security-management capabilities are supplied by [XORCISM](https://github.com/XORCISM-AI/XORCISM). ONEX documents lab configuration, evaluation and learning outcomes; it is not a replacement for or original authorship claim over XORCISM. Review applicable licensing and confidentiality terms before further redistribution.

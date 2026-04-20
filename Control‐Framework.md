# Control Framework

## Overview

Synapse3P includes a built-in SOX/SOC2 control framework with 20 automated controls across 6 domains. Controls are tested nightly via GitHub Actions and results are stored as immutable evidence records.

## Control domains

| Domain | Code prefix | Description |
|---|---|---|
| Access Control | AC | Who can do what, role enforcement, segregation of duties |
| Change Management | CM | How system changes are controlled and reviewed |
| Financial Integrity | FI | Accuracy and completeness of financial records |
| Vendor Risk | VR | Third-party onboarding, review cadence, documentation |
| BC/DR | BC | Business continuity and disaster recovery |
| Monitoring | MO | Infrastructure health, security controls, external signals |

## Full control catalogue

### Access Controls

| ID | Title | Frequency | SOX | SOC2 | Automated |
|---|---|---|---|---|---|
| AC-01 | User access review | Monthly | ✓ | CC6.1 | ✓ |
| AC-02 | Privileged access monitoring | Weekly | ✓ | CC6.2 | ✓ |
| AC-03 | Access termination | Per event | ✓ | CC6.1 | ✓ |
| AC-04 | Payment four-eyes enforcement | Continuous | ✓ | CC9.1 | ✓ |

### Change Management

| ID | Title | Frequency | SOX | SOC2 | Automated |
|---|---|---|---|---|---|
| CM-01 | Code change control | Continuous | ✓ | CC8.1 | Manual attestation |
| CM-02 | Database migration control | Per event | ✓ | CC8.1 | Manual attestation |
| CM-03 | No unauthorised database changes | Monthly | ✓ | CC8.1 | Manual attestation |

Note: CM controls are verified through GitHub Actions artefacts and Prisma migration history — not runtime database state.

### Financial Integrity

| ID | Title | Frequency | SOX | SOC2 | Automated |
|---|---|---|---|---|---|
| FI-01 | Payment amendment four-eyes | Continuous | ✓ | CC9.1 | ✓ |
| FI-02 | Financial audit trail completeness | Daily | ✓ | CC7.2 | ✓ |
| FI-03 | ERP transaction integrity | Daily | ✓ | CC7.2 | ✓ |
| FI-04 | Multi-currency integrity | Continuous | ✓ | CC7.1 | ✓ |

### Vendor Risk

| ID | Title | Frequency | SOX | SOC2 | Automated |
|---|---|---|---|---|---|
| VR-01 | Vendor onboarding completeness | Monthly | | CC9.2 | ✓ |
| VR-02 | High-risk vendor review cadence | Monthly | | CC9.2 | ✓ |
| VR-03 | Third-party review documentation | Quarterly | | CC9.2 | ✓ |

### BC/DR

| ID | Title | Frequency | SOX | SOC2 | Automated |
|---|---|---|---|---|---|
| BC-01 | Backup verification | Daily | ✓ | A1.2 | ✓ |
| BC-02 | RTO/RPO documentation | Quarterly | | A1.3 | ✓ |
| BC-03 | System availability monitoring | Continuous | | A1.1 | ✓ |

### Monitoring

| ID | Title | Frequency | SOX | SOC2 | Automated |
|---|---|---|---|---|---|
| MO-01 | Nightly health check | Daily | | CC7.1 | ✓ |
| MO-02 | Security controls verification | Daily | | CC7.1 | ✓ |
| MO-03 | Third-party external signal monitoring | Daily | | CC9.2 | ✓ |

## How controls are tested

Each automated control runs via `src/lib/controls/ControlTestRunner.ts`. The runner:

1. Queries the database for relevant records
2. Evaluates whether the control is operating effectively
3. Returns a status: PASS, FAIL, WARNING, NOT_RUN, or ERROR
4. Creates an immutable ControlTestResult record with full details
5. Sends an alert via Resend if status is FAIL

Results are visible in the Controls dashboard at `/dashboard/controls`.

## Audit periods

An audit period represents a formal review window — e.g. "SOC2 Type II Q1 2026". 

Lifecycle:
1. **OPEN** — controls are being tested, evidence is being collected
2. **CLOSED** — period end date has passed, n
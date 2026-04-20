# Roles and Permissions

## Role overview

| Role | Description | Portal |
|---|---|---|
| ADMIN | Full platform access, system configuration | Internal |
| CFO | Financial oversight, final onboarding approval, payment controls | Internal |
| CONTROLLER | Financial controls, reporting, ERP sync | Internal |
| FINANCE_MANAGER | Day-to-day entity and payment management | Internal |
| AP_CLERK | Accounts payable operations, invoice processing | Internal |
| LEGAL | Legal and compliance review (onboarding Step 2) | Internal |
| CISO | Cybersecurity and data privacy assessment (onboarding Steps 3 and 4) | Internal |
| AUDITOR | Read-only access to controls, audit periods, and evidence | Internal |
| VENDOR | Vendor self-service portal | External |
| CLIENT | Client portal | External |

## Navigation access by role

| Page | ADMIN | CFO | CONTROLLER | FINANCE_MANAGER | AP_CLERK | LEGAL | CISO | AUDITOR | VENDOR | CLIENT |
|---|---|---|---|---|---|---|---|---|---|---|
| Dashboard | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | |
| Entities | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | |
| Reports | ✓ | ✓ | ✓ | ✓ | ✓ | | | | | |
| Controls | ✓ | ✓ | ✓ | | | | | ✓ | | |
| Audit Periods | ✓ | ✓ | ✓ | | | | | ✓ | | |
| Vendors | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | | |
| Documents | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | | | |
| Portal | | | | | | | | | ✓ | ✓ |

## Onboarding wizard step ownership

| Step | Title | Owner Role |
|---|---|---|
| 1 | Basic information | FINANCE_MANAGER |
| 2 | Legal & compliance review | LEGAL |
| 3 | Cybersecurity assessment | CISO |
| 4 | Data privacy review | CISO |
| 5 | Bank account & payment setup | FINANCE_MANAGER |
| 6 | NetSuite vendor link | FINANCE_MANAGER |
| 7 | Final approval | CFO or CONTROLLER |

Note: ADMIN can complete any step regardless of ownership.

## Payment instruction controls

| Action | Allowed roles |
|---|---|
| Create payment instruction | AP_CLERK, FINANCE_MANAGER, CONTROLLER, CFO, ADMIN |
| Approve payment instruction | FINANCE_MANAGER, CONTROLLER, CFO, ADMIN (must differ from creator) |
| Request amendment | AP_CLERK, FINANCE_MANAGER, CONTROLLER, CFO, ADMIN |
| Approve amendment | FINANCE_MANAGER, CONTROLLER, CFO, ADMIN (must differ from requester) |
| Send to ERP | FINANCE_MANAGER, CONTROLLER, CFO, ADMIN |

## Four-eyes policy

The following actions require two different people — the maker and a different approver:

- Payment instruction approval — approver cannot be the same person as the creator
- Payment instruction amendment approval — reviewer cannot be the same person as the requester
- Amount, vendor, and bank account changes always require four-eyes regardless of role

## RLS policy summary

All database tables enforce org-level isolation via Row Level Security. No user can read or write data belonging to a different organisation. Role-based policies further restrict access within an org:

- Bank account data — ADMIN, FINANCE_MANAGER, CONTROLLER, CFO only
- Due diligence data — ADMIN, FINANCE_MANAGER, CONTROLLER, CFO only
- Risk scores — ADMIN, FINANCE_MANAGER, CONTROLLER, CFO only
- Audit logs — ADMIN, CONTROLLER, CFO only
- ERP sync logs — ADMIN, FINANCE_MANAGER, CONTROLLER, CFO only
- Payment executions — ADMIN, FINANCE_MANAGER, CONTROLLER, CFO only

## Adding a new role

See [Development Guide](Development-Guide#adding-a-new-role) for the step-by-step process.
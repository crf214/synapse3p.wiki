# Data Model

## Overview

Synapse3P has 65+ database tables across 7 phases of development. All tables follow these conventions:

- Every table has an `id` field using cuid() as primary key
- Every table has an `orgId` field for multi-tenant isolation
- Row Level Security is enabled on every table
- Timestamps (`createdAt`, `updatedAt`) on all mutable tables
- Append-only tables (audit logs, versions) have no `updatedAt`

## Schema phases

### Phase 1 — Foundation
Core auth and multi-tenancy:
- `organisations` — tenant root record
- `org_members` — user-to-org assignments with roles
- `users` — user profiles
- `audit_events` — immutable mutation log (every write operation)

### Phase 2 — Entity Master
Third-party entity management:
- `entities` — master record for all third parties with self-referential hierarchy (parentId, ultimateParentId)
- `entity_classifications` — many-to-many entity type assignments (VENDOR, COUNTERPARTY, BROKER etc.)
- `entity_bank_accounts` — multiple bank accounts per entity (encrypted account details)
- `entity_due_diligence` — KYC/KYB/sanctions status per entity
- `entity_financials` — payment terms, GL codes, spend tracking
- `entity_risk_scores` — append-only risk score history with component breakdown
- `entity_org_relationships` — per-subsidiary relationship config and onboarding status
- `service_catalogue` — master list of service types
- `service_engagements` — entity-to-service mappings with contracts and SLA tracking

### Phase 3 — PO Management and Documents
Purchase orders and document lifecycle:
- `processing_rules` — admin-configurable routing rules (FULL_PO, LIGHTWEIGHT, STP, CONTRACT_REQUIRED)
- `processing_rule_evaluations` — every routing decision recorded for audit and analytics
- `approval_workflows` — configurable approval steps per category and threshold
- `purchase_orders` — PO core with type (FIXED, OPEN, BLANKET) and track
- `po_line_items` — multi-line support per PO
- `po_approvals` — step-by-step approval records
- `po_amendments` — version history of all PO changes
- `goods_receipts` — partial and full receipt recording for 3-way matching
- `documents` — master document table covering all doc types with e-sign support
- `contracts` — contract lifecycle extending Document

### Phase 4 — TPM and Bill Pay
Third-party management and invoice processing:
- `onboarding_workflows` — configurable step definitions per entity type
- `onboarding_instances` — per-entity onboarding progress tracking
- `third_party_reviews` — cyber, legal, and privacy scores per entity
- `review_cadences` — risk-based review scheduling rules
- `entity_activity_logs` — unified timeline per entity (all interaction types)
- `recurring_schedules` — expected invoice patterns with compound tolerance model
- `invoices` — invoice records with source, matching type, and risk link
- `risk_evaluations` — scored risk assessment per invoice with explanation JSON
- `invoice_decisions` — AUTO_APPROVE, REVIEW, ESCALATE, or REJECT with reasoning
- `payment_executions` — payment attempt records per invoice
- `external_signal_configs` — per-entity monitoring configuration
- `external_signals` — detected news and stock price signals
- `entity_stock_prices` — daily stock price history (18-month backfill)

### Phase 5 — ERP Integration
NetSuite integration and payment controls:
- `payment_instructions` — approved invoices queued for ERP with four-eyes controls
- `payment_instruction_versions` — append-only version history
- `payment_instruction_amendments` — pending changes with partial unique indexes
- `erp_transactions` — NetSuite transactions involving Synapse3P entities
- `erp_transaction_versions` — change history for ERP transactions
- `erp_periods` — NetSuite accounting period open/close tracking
- `erp_sync_logs` — every sync run recorded with counts and errors

### Phase 6 — Reporting and Infrastructure
Analytics and operational support:
- `fx_rates` — daily spot rates for 29 currencies against USD
- `report_snapshots` — pre-computed report data by org and type

### Control Framework
SOX/SOC2 compliance infrastructure:
- `controls` — 20 named controls with domain, frequency, and SOC2 criteria
- `audit_periods` — formal review windows with OPEN, CLOSED, LOCKED lifecycle
- `control_test_results` — append-only automated test results per control
- `control_evidence` — structured evidence collection with storage references
- `bc_dr_records` — BC/DR test and incident records with RTO/RPO tracking

## Key relationships
Organisation (1) ──── (many) OrgMember
Organisation (1) ──── (many) Entity (via EntityOrgRelationship)
Entity (1) ──── (many) EntityClassification
Entity (1) ──── (many) EntityBankAccount
Entity (1) ──── (1) EntityDueDiligence
Entity (1) ──── (1) EntityFinancial
Entity (1) ──── (many) EntityRiskScore
Entity (0..1) ──── (many) Entity (parent/child hierarchy)
Entity (1) ──── (many) ServiceEngagement
ServiceEngagement (many) ──── (1) ServiceCatalogue
Entity (1) ──── (many) Invoice
Invoice (1) ──── (0..1) RiskEvaluation
Invoice (1) ──── (0..1) InvoiceDecision
Invoice (1) ──── (many) PaymentExecution
Invoice (1) ──── (0..1) PaymentInstruction
PurchaseOrder (1) ──── (many) POLineItem
PurchaseOrder (1) ──── (many) POApproval
PurchaseOrder (1) ──── (many) POAmendment
Control (1) ──── (many) ControlTestResult
AuditPeriod (1) ──── (many) ControlTestResult

## Multi-tenancy

Every table has an `orgId` field. Row Level Security policies enforce that users can only read and write rows where `orgId` matches their JWT claim. The `organisations` table is the root — all other data hangs off an org.

A single real-world company can have multiple subsidiary orgs in Synapse3P. Entity records live in a master database shared across all orgs via `EntityOrgRelationship` — each subsidiary has its own relationship config per entity.

## Immutable tables

These tables are append-only by design — no updates or deletes are permitted via RLS:

- `audit_events` — all system mutations
- `payment_instruction_versions` — payment instruction history
- `erp_transaction_versions` — ERP transaction change history
- `control_test_results` — control test evidence
- `entity_risk_scores` — risk score history
- `po_amendments` — PO change history
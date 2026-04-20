# ERP Integration

## Overview

Synapse3P integrates with NetSuite as its ERP system of record. The integration uses an adapter pattern that allows the mock implementation to be swapped for the real NetSuite REST API by setting a single environment variable.

## Division of responsibility

| Synapse3P owns | NetSuite owns |
|---|---|
| Entity creation and master record | Financial books and records |
| Onboarding workflow and due diligence | GL journal entries |
| Risk scoring and third-party monitoring | AP ledger and vendor bills |
| Payment instruction approval | Payment execution |
| Audit trail of process decisions | Financial reporting |
| Document and contract management | Period close and reconciliation |
| Payment history (from confirmations) | Bank reconciliation |

## Interface points

There are exactly three interface points between Synapse3P and NetSuite:

### 1. Payment instruction (outbound)
When an invoice is approved in Synapse3P, a PaymentInstruction record is created and queued. Finance team triggers the send to NetSuite manually. The instruction contains:
- Vendor NetSuite ID
- Amount and currency
- Due date
- PO reference
- Memo

NetSuite creates the vendor bill and executes payment.

### 2. Payment confirmation (inbound)
NetSuite returns a reference number and execution date. This is written to Synapse3P's PaymentExecution table and updates the payment history used by the risk engine.

### 3. Vendor master sync (inbound)
Periodic pull of NetSuite vendor records to keep Synapse3P entity records current. Finance team triggers manually.

## Adapter pattern

All ERP calls go through the `IErpAdapter` interface defined in `src/lib/erp/IErpAdapter.ts`.

```typescript
// Always use the factory — never instantiate adapters directly
import { getErpAdapter } from '@/lib/erp'
const adapter = getErpAdapter()
```

The factory returns:
- `MockErpAdapter` — when `NETSUITE_ACCOUNT_ID` is not set (default)
- `NetSuiteRestAdapter` — when `NETSUITE_ACCOUNT_ID` is set

## Switching to real NetSuite

1. Obtain NetSuite credentials:
   - Account ID
   - Consumer key and secret (TBA — Token Based Authentication)
   - Token ID and secret

2. Add to environment variables:
```env
NETSUITE_ACCOUNT_ID=your_account_id
NETSUITE_CONSUMER_KEY=...
NETSUITE_CONSUMER_SECRET=...
NETSUITE_TOKEN_ID=...
NETSUITE_TOKEN_SECRET=...
```

3. Implement the TODO methods in `src/lib/erp/NetSuiteRestAdapter.ts`
   Each method has a clear comment explaining the NetSuite REST endpoint to call.

4. Add the NetSuite domain to the outbound allowlist in `src/lib/security/outbound.ts`
   This happens automatically when `NETSUITE_ACCOUNT_ID` is set.

5. Test with `GET /api/erp/test-connection`

## ERP sync API routes

| Route | Method | Description |
|---|---|---|
| /api/erp/sync | POST | Run full sync or specific type (?type=vendors\|transactions\|periods) |
| /api/erp/sync-logs | GET | Paginated sync history |
| /api/erp/test-connection | GET | Verify adapter connectivity |

## Transaction versioning

Every NetSuite transaction that involves a Synapse3p entity is stored in `erp_transactions`. If NetSuite changes a transaction after Synapse3P has recorded it:

1. The change is detected on the next sync
2. A new `ErpTransactionVersion` record is created with the previous and new values
3. If the period was already closed when the change was detected, an alert is sent
4. NetSuite is always master — Synapse3P auto-updates

## Period management

NetSuite accounting periods are tracked in the `erp_periods` table. When a period closes:
- All ErpTransaction records for that period are marked `periodClosed: true`
- Any subsequent changes to transactions in that period trigger an alert
- Post-close changes are still auto-applied but flagged for human review

## Payment instruction controls

Payment instructions have the highest security controls in the platform:

- Four-eyes required for approval (maker ≠ approver)
- Amendments to amount, vendor, or bank account require four-eyes
- Partial unique indexes prevent duplicate pending amendments
- Every state change creates an immutable PaymentInstructionVersion record
- Post-send amendments require full re-approval and NetSuite notification

## NetSuite entity matching

When onboarding a new entity, Step 6 of the onboarding wizard links the entity to its NetSuite vendor record:

1. System fetches all vendors from NetSuite adapter
2. Scores each vendor against the entity using name similarity and registration number matching
3. Returns top 5 suggestions with confidence scores
4. User confirms or overrides the match
5. Confirmed NetSuite vendor ID stored in `entity.metadata.erpVendorId`

The reconciliation page at `/dashboard/entities/reconciliation` shows:
- Matched entities (have NetSuite link)
- Unmatched in Synapse3P (no NetSuite link yet)
- Unmatched in NetSuite (vendor exists but no Synapse3P entity)
# Architecture Overview

## System boundaries

Synapse3P is the process and intelligence layer that sits above systems of record. It does not replace ERP, banking, or legal systems — it connects them and provides the workflow, audit trail, and risk context they lack individually.

┌─────────────────────────────────────────────────────┐
│                    Synapse3P                        │
│                                                     │
│  Entity Management  │  Process Management           │
│  Risk Intelligence  │  Controls Framework           │
│  Document Store     │  Reporting & Analytics        │
└──────────┬──────────────────────┬───────────────────┘
│                      │
┌──────▼──────┐        ┌──────▼──────┐
│   NetSuite  │        │    Banks    │
│  (ERP/GL)   │        │  (Payments) │
└─────────────┘        └─────────────┘

## Application layers

### Frontend
- Next.js 14 App Router
- Server components for data fetching
- Client components for interactivity
- Tailwind CSS for styling
- Role-aware navigation via UserContext

### Backend
- Next.js API routes (serverless functions on Vercel)
- iron-session for session management
- Prisma ORM for all database access
- Rate limiting on all routes
- Standardised error handling via AppError hierarchy

### Database
- PostgreSQL hosted on Supabase
- Row Level Security on all 65+ tables
- Multi-tenant via orgId on every table
- Prisma migrations for all schema changes
- Immutable audit_events table for all mutations

### Security layers
1. Edge middleware — session validation, rate limiting
2. API route — role checks, input validation
3. Service layer — business rule enforcement (four-eyes etc.)
4. Database — Row Level Security policies
5. Outbound — allowlisted external requests only

## Key architectural decisions

### Synapse3P is master for entity records
Entities are created in Synapse3P first, then linked to NetSuite vendor IDs. NetSuite is master for financial data only.

### NetSuite integration is adapter-based
All ERP calls go through IErpAdapter. MockErpAdapter is active until NETSUITE_ACCOUNT_ID is set. Swap requires zero application code changes.

### Iron-session not Supabase Auth JWTs for app auth
The app uses iron-session cookies for session management. Supabase Auth JWTs are used for RLS enforcement via custom claims (org_id, role injected into app_metadata).

### Multi-currency — never sum across currencies
All financial aggregations are grouped by currency. No cross-currency sums anywhere in the codebase. FX rates stored daily for optional USD equivalent display.

### Audit trail from day one
Prisma middleware writes to audit_events on every mutation. This table is append-only with no update or delete RLS policy.

## Nightly batch jobs (GitHub Actions 2am UTC)

1. Health checks — 17 infrastructure and security checks
2. External signals — news and stock price monitoring
3. FX rates — fetch latest rates from ECB via Frankfurter
4. Report snapshots — pre-compute AP aging, spend, risk, workload
5. Control tests — run all 20 SOX/SOC2 controls
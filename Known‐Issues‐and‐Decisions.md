# Known Issues and Decisions

## Known vulnerabilities

### Next.js high severity (tracked, not yet resolved)

**Affected version:** 14.2.35  
**Fix requires:** Next.js 15+ (breaking change upgrade)  
**Scheduled:** GitHub Issue #4  
**Risk assessment:** DoS vulnerabilities only — no data exfiltration or auth bypass risk  
**Mitigations in place:** Rate limiting on all API routes, Vercel DDoS protection

CVEs:
- GHSA-9g9p-9gw9-jx7f — DoS via Image Optimizer remotePatterns
- GHSA-h25m-26qc-wcjf — DoS via insecure React Server Components
- GHSA-ggv3-7p47-pfv8 — HTTP request smuggling in rewrites
- GHSA-3x4c-7xq6-9pq8 — Unbounded next/image disk cache growth
- GHSA-q4gf-8mx6-v5v3 — DoS with Server Components

**Last reviewed:** 2026-04-19

---

## Architecture decisions

### ADR-01: Iron-session over Supabase Auth JWTs for session management

**Decision:** Use iron-session cookies for application session management rather than Supabase Auth JWTs directly.

**Reason:** The app was built with iron-session before Supabase's Next.js SSR helpers matured. Iron-session gives full control over session shape and works well with the App Router. Supabase Auth JWTs are still used for RLS enforcement via custom claims injected into `app_metadata`.

**Trade-off:** Two auth layers to maintain. If migrating to Supabase SSR helpers in future, both session management and JWT claims would need updating.

---

### ADR-02: NetSuite adapter pattern with mock default

**Decision:** All ERP calls go through `IErpAdapter`. `MockErpAdapter` is the default until `NETSUITE_ACCOUNT_ID` is set.

**Reason:** NetSuite credentials were not available during initial build. The adapter pattern allows the full application to be built, tested, and demonstrated without a live ERP connection.

**Trade-off:** `NetSuiteRestAdapter` methods are stubs with TODOs. Real implementation required before production ERP integration.

---

### ADR-03: RLS via app_metadata JWT claims

**Decision:** RLS policies read `org_id` and `role` from `auth.jwt()->'app_metadata'` rather than the standard JWT claims path.

**Reason:** Supabase's custom access token hook injects claims into `app_metadata` rather than the top-level JWT. Attempts to use the hook to inject at the top level failed — `app_metadata` injection works reliably.

**Trade-off:** RLS policies use `auth.jwt()->'app_metadata'->>'org_id'` syntax which is slightly less standard. Any new RLS policy must use this path.

---

### ADR-04: Prisma cuid() over UUID for primary keys

**Decision:** All primary keys use Prisma's `cuid()` default rather than PostgreSQL's `gen_random_uuid()`.

**Reason:** Prisma generates cuids in the application layer, avoiding a round-trip to the database for ID generation. Cuids are URL-safe and collision-resistant.

**Trade-off:** NetSuite and other external systems use UUIDs. The `erpVendorId` stored in `entity.metadata` is a NetSuite string ID, not a cuid — this is intentional.

---

### ADR-05: Multi-currency — no cross-currency aggregation

**Decision:** No financial sum ever crosses currency boundaries. All aggregations are grouped by currency.

**Reason:** Summing amounts in different currencies produces meaningless numbers. FX conversion is optional and clearly labelled as approximate.

**Trade-off:** Reporting is more complex — every financial view shows multiple rows (one per currency) rather than a single total. USD equivalent is shown alongside native currency where FX rates are available.

---

### ADR-06: Synapse3P is master for entity records

**Decision:** Entities are always created in Synapse3P first, then linked to NetSuite vendor IDs. NetSuite is master for financial data only.

**Reason:** Synapse3P holds the qualitative data — risk scores, due diligence, onboarding history, compliance documents — that NetSuite doesn't capture. Creating entities in Synapse3P first ensures this data exists before any financial transactions occur.

**Trade-off:** Requires a matching step (Step 6 of onboarding) to link Synapse3P entities to NetSuite vendors. Unmatched entities are visible on the reconciliation page.

---

## Pending decisions

### PD-01: Email parsing for invoice ingestion

**Status:** Not yet designed  
**Context:** Invoices can arrive via email forwarded to a processing inbox. The architecture for parsing these emails, extracting invoice data, and routing to the invoice queue has not been decided.  
**Options under consideration:**
- Resend inbound email parsing
- SendGrid Inbound Parse webhook
- Microsoft 365 mailbox polling via Graph API
- Manual forwarding with structured subject line parsing

**GitHub Issue:** #1

---

### PD-02: Bank API integration for payment execution

**Status:** Schema designed, implementation pending  
**Context:** Payment rail BANK_API is defined in the schema but no bank API adapter has been built. Currently ERP pay run and Stripe are the only implemented rails.  
**Blocked by:** Requires specific bank API credentials and documentation.

---

### PD-03: Sanctions list integration

**Status:** Designed, not built  
**Context:** The due diligence schema supports sanctions screening but the automated check against OFAC or other sanctions lists has not been implemented.  
**Planned approach:** OFAC SDN list daily download (free, public) — extend the external signals batch job.

---

### PD-04: Microsoft Teams notifications

**Status:** Stub only  
**Context:** Teams notifications for approvals and alerts are referenced in the codebase as TODO comments. The Teams webhook integration has not been built.  
**Planned approach:** Incoming webhook per channel, triggered from the existing notification points in the codebase.

---

## Technical debt

| Item | Priority | Notes |
|---|---|---|
| Next.js v15 upgrade | High | Resolves 4 high severity CVEs — GitHub Issue #4 |
| Prisma v7 upgrade | Medium | Currently on v5.22, v7.7 available — major version upgrade |
| NetSuiteRestAdapter TODOs | High | All methods are stubs — required before ERP go-live |
| /dashboard/reviews page | Medium | Nav item exists but page not yet built — 404 for LEGAL/CISO users |
| img vs Next.js Image | Low | 2 ESLint warnings in Sidebar and profile page |
| CM controls manual attestation | Medium | CM-01/02/03 return NOT_RUN — need manual evidence collection process |
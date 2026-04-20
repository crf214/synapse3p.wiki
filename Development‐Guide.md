# Development Guide

## Prerequisites

- Node.js 24+
- npm
- Git + GitHub CLI (gh)
- Homebrew (macOS)

## Local setup

```bash
# Clone the repository
git clone https://github.com/crf214/synapse3p.git
cd synapse3p

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env.local
# Fill in all values in .env.local — see Environment Variables section below
```

## Environment variables

Required:
```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
DATABASE_URL=postgresql://...supabase.com:6543/postgres?pgbouncer=true
DIRECT_URL=postgresql://...supabase.com:5432/postgres
SESSION_SECRET=<generate with: openssl rand -hex 32>
SUPABASE_SERVICE_KEY=sb_secret_...
```

Optional:
```env
RESEND_API_KEY=re_...          # Email alerts and notifications
NEWS_API_KEY=...               # External news signal monitoring
NETSUITE_ACCOUNT_ID=...        # ERP integration (mock used if not set)
ALERT_EMAIL=you@example.com    # Where nightly failure alerts go
```

## Running locally

```bash
npm run dev          # Starts at http://localhost:3001
```

## Database commands

```bash
npx prisma migrate dev          # Create and apply a new migration
npx prisma migrate dev --name   # Create migration with a name
npx prisma generate             # Regenerate Prisma client after schema change
npx prisma db seed              # Run seed script
npx prisma studio               # Visual database browser
```

## Testing

```bash
npx vitest run                  # Run all tests once
npx vitest                      # Watch mode
npx vitest run --reporter=verbose  # Verbose output
```

## Linting and type checking

```bash
npm run lint                    # ESLint
npx tsc --noEmit                # TypeScript type check
```

## Seeding demo data

```bash
npx tsx scripts/seed-controls.ts    # Seed 20 SOX/SOC2 controls
npx tsx scripts/seed-demo.ts        # Seed realistic demo entities and transactions
```

## Running nightly batch jobs manually

```bash
npx tsx scripts/health-check.ts         # Run all 17 health checks
npx tsx scripts/external-signals.ts     # Fetch news and stock signals
npx tsx scripts/fetch-fx-rates.ts       # Fetch today's FX rates
npx tsx scripts/compute-snapshots.ts    # Pre-compute report snapshots
npx tsx scripts/run-controls.ts         # Run all SOX/SOC2 control tests
```

## Test accounts (local/dev only)

All passwords: `password123`

| Email | Role |
|---|---|
| admin.acme@test.com | ADMIN |
| finance_manager.acme@test.com | FINANCE_MANAGER |
| controller.acme@test.com | CONTROLLER |
| cfo.acme@test.com | CFO |
| ap_clerk.acme@test.com | AP_CLERK |
| legal.acme@test.com | LEGAL |
| ciso.acme@test.com | CISO |
| auditor.acme@test.com | AUDITOR |
| vendor.acme@test.com | VENDOR |
| client.acme@test.com | CLIENT |

## Development workflow

1. Create a branch for your change: `git checkout -b feat/your-feature`
2. Make changes using Claude Code or VS Code
3. Run `npx tsc --noEmit` to verify no TypeScript errors
4. Run `npx vitest run` to verify tests pass
5. Run `npm run lint` to verify no lint errors
6. Commit: `git add -A && git commit -m "feat: description"`
7. Push: `git push`
8. CI runs automatically — verify it goes green on GitHub Actions
9. Merge to main — Vercel deploys automatically

## Adding a new database table

1. Add the model to `prisma/schema.prisma`
2. Run `npx prisma migrate dev --name descriptive_name`
3. Run `npx prisma generate`
4. Add RLS policies in Supabase SQL Editor
5. Grant PostgREST access: `GRANT SELECT, INSERT, UPDATE, DELETE ON TABLE public.your_table TO authenticated`
6. Add to health check if it's a core table
7. Commit migration file to git

## Adding a new role

1. Add to OrgRole enum in `prisma/schema.prisma`
2. Run `npx prisma migrate dev --name add_role_name`
3. Add seed users in `prisma/seed.ts`
4. Update Sidebar NAV_ITEMS in `src/components/shared/Sidebar.tsx`
5. Update ROLE_LABEL map in Sidebar
6. Update relevant RLS policies if needed
7. Update JWT hook if role needs special claims
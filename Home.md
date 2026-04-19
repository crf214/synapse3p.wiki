Welcome to the synapse3p wiki!
# Synapse3P — Developer Wiki

Enterprise corporate operations platform for third-party management, business process automation, and internal controls.

## Quick links

- [Architecture Overview](Architecture-Overview)
- [Development Guide](Development-Guide)
- [Data Model](Data-Model)
- [Roles and Permissions](Roles-and-Permissions)
- [Control Framework](Control-Framework)
- [ERP Integration](ERP-Integration)
- [Deployment](Deployment)
- [Known Issues and Decisions](Known-Issues-and-Decisions)

## Repository

- **GitHub**: github.com/crf214/synapse3p
- **Production**: your Vercel production URL
- **Supabase**: doovmfvxtthahgirqzfl.supabase.co

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14, Tailwind CSS, TypeScript |
| Backend | Next.js API routes, TypeScript |
| Database | PostgreSQL via Supabase |
| ORM | Prisma 5 |
| Auth | Supabase Auth + iron-session |
| Storage | Supabase Storage |
| Hosting | Vercel |
| CI/CD | GitHub Actions |
| ERP | NetSuite (mock adapter — real credentials pending) |
| Email | Resend |
| Monitoring | Nightly health checks via GitHub Actions |
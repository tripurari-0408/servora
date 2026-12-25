# SevaList — Every Service. One Platform.

> **Brand:** Public brand **SevaList** (chosen 24 Dec 2026), tagline *Every Service. One Platform.* `servora` is only the private GitHub repository/codename — similar names (Servora, Haazir, Townzy) already operate in this space in India, so they are not used publicly. SevaList is descriptive, so trademark/domain clearance is still required before public launch or spending on a domain.

Hyperlocal marketplace connecting customers in **Patna, Bihar** with independent skilled workers and local service shops. Customers choose their worker and see prices first; workers set their own prices and availability. Hindi + English. Expanding the IIT Patna Capstone-II *Local Service Directory* project into a startup.

> **Status:** Phase 1 (research/foundation) + core Phase 2 MVP. The app runs with **clearly-labelled demo data** until Supabase env vars are set. Payments are **not live**. Nothing here is deployed.

## Run locally
```bash
npm install
npm run dev        # http://localhost:3000  (demo data)
npm test           # unit tests
npm run typecheck && npm run build
```
To use live data: copy `.env.example` to `.env.local`, fill `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` (anon key only — never the service-role key), restart.

## Pages
`/` homepage · `/services` directory (search, category/locality/price/rating/verified/availability filters, sort) · `/workers/[id]` profile · `/book/[id]` service request / quotation flow · `/login` `/register` (customer/worker/business) · `/dashboard/customer|worker|business` · `/admin` verification queue.

## Stack
Next.js (App Router) + React + TypeScript + Tailwind + Lucide · Supabase (PostgreSQL, Auth, RLS, Storage, Realtime later) · Vitest · GitHub Actions CI. See `docs/architecture.md`.

## Docs
- [Competitor research](docs/competitor-research.md) · [PRD](docs/PRD.md) · [Architecture](docs/architecture.md)
- [Database](docs/database.md) · [Security](docs/security.md) · [API](docs/api.md) · [Roadmap](docs/roadmap.md)
- Supabase: `supabase/migrations/`, `supabase/seed.sql`, `supabase/inspect-existing.sql`

## Existing academic database — read before touching it
The Capstone Supabase project `local-service-directory` already has 10 tables, RLS + 33 policies, `is_admin()`, `prevent_role_escalation()` and verification-field protection. **Do not run migration 0001 blindly on it.** First run the read-only `supabase/inspect-existing.sql` (covers step 12.5.2: worker approval status + category UUIDs before inserting a test `worker_services` row; that table is currently empty) and compare schemas. Migrations are for a fresh dev environment.

## Team (Capstone-II)
Saurabh — frontend/public directory · Tripurari — auth/worker · Riya — admin · Irfan — database (Supabase/PostgreSQL/RLS).

## Branches
`main` (stable) ← `develop` ← `feature/*`, `fix/*`. See CONTRIBUTING.md.

<!-- auto-deploy connected: GitHub main -> Vercel sevalist -->

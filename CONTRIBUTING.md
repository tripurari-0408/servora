# Contributing

Branches: `main` (stable) ← `develop` ← `feature/<name>` / `fix/<name>`. Open PRs into `develop`; squash-merge with a clear title.

Before pushing: `npm test && npm run typecheck && npm run build` must pass (CI runs the same).
- Never commit secrets (`.env*`, service-role keys, passwords). Anon key goes in `.env.local` only.
- DB changes = new numbered migration in `supabase/migrations/`; never edit an applied migration; never run migrations on the Capstone DB without inspecting it first.
- Every new table: RLS enabled + policies + indexes in the same migration.
- Demo data must stay labelled as demo; no fake reviews/ratings/guarantees.
- Keep UI simple, mobile-first, Hindi+English strings for key flows.

---
status: accepted
---

# Next.js + Supabase, hosted on Vercel

The app is a single Next.js (TypeScript) project: the PWA screens plus the modules under `src/modules/*`. Supabase provides Postgres, authentication and row-level security. It's hosted on Vercel. We chose it because it is the shortest path for one developer to ship a PWA with login, a relational database and per-Academy isolation (D1, D3). We accept vendor lock-in on Supabase Auth and on Vercel-specific features in exchange for that speed.

## Considered options

- **Cloudflare-first (Vite PWA + Workers API + Supabase Postgres + R2):** possibly free even for commercial use (not verified), but more do-it-yourself and limited to 10 ms of CPU per request on the free plan. Rejected for now: too much plumbing for one developer.

## Consequences

- **Vercel Hobby is non-commercial only.** It's acceptable for the unpaid pilot; we must move to Pro (about US$20/month) before charging the first Academy. ([Vercel fair use guidelines](https://vercel.com/docs/limits/fair-use-guidelines))
- **Supabase Free pauses a project after about 7 days of low activity, and it has no point-in-time recovery.** Export data regularly during the pilot; move to Pro once an Academy pays. ([Supabase project pausing](https://supabase.com/docs/guides/platform/free-project-pausing))
- Artwork photos don't go in Supabase's free file storage, which is too small at our scale (D4). Their storage is a separate decision.
- Library versions are pinned when scaffolding, after checking current docs.

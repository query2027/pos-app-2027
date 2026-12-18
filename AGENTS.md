# AGENTS.md

pOS is a React 19 + Vite property-management PWA with a Hono API that runs on Cloudflare Pages (backed by Supabase) or plain Node.js. The README covers setup and deployment; CONTRIBUTING.md covers the code layout and conventions.

## Key directories

- `src/screens/{owner,tenant,staff,shared,tools,public,auth}`: screens, lazy-loaded per role. Roles are chosen in `src/App.tsx` (`Gate`). The tab bar becomes a side rail at ≥768px wide and ≥500px tall.
- `src/components/kit.tsx`: shared UI primitives (Page, Sheet, Toast, TabBar…).
- `src/lib/ui/`: motion, springs, gestures, keyboard shortcuts, sounds and the tour.
- `src/styles/global.css`: global styles (~9k lines). Later rules override earlier ones, so new cross-screen fixes are appended at the end. Screen stylesheets (`owner.css`, `ops.css`, `tenant.css`, `auth.css`, `public.css`, `upi.css`, `quicksearch.css`) are imported by their screens.
- `server/`: the Hono API (`api.ts`), route groups (`routes/`), business logic (`domain/`) and the Drizzle schema (`db/schema.ts`). `server/handler.ts` is shared by the Pages Function (`functions/[[path]].ts`) and the Node runtime (`server/node/`).
- `cron/`: the `pos-cron` Cloudflare Worker that triggers the daily cycle.
- `drizzle/`: SQL migrations, applied to Supabase by CI.

## Conventions

- Hosting is Cloudflare Pages (with the `pos-cron` Worker) plus the Node runtime, with Supabase for Postgres, auth and storage. Keep both runtimes working.
- Every motion must respect `:root[data-motion="reduce"]`, `prefers-reduced-motion` and `:root[data-perf="lite"]`.
- Run `npm run format && npm run typecheck && npm test` before shipping.

## Non-obvious decisions

- Local demo: `node server/node/index.ts --local` (PGlite + stand-in auth). Auth is cookie-based; API calls from the page send the header `x-pos-client: 1`.
- Money and meter invariants are enforced by triggers in the migration SQL, and every table has row level security with no policies so Supabase's Data API exposes nothing.
- Migrations run in folder-name order. Create them with `npm run db:generate` and keep the generated folder name. Never edit or rename a migration a database has already applied.

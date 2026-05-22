# pro-scout-app

Standalone deployment of the VCT 2026 China Stage 1 opposition-scouting site.

Forked from the `pro-scout` module inside [helldock-app](../helldock-app)
to run as its own Vercel project. Reads from the same Supabase database
(project `nhtkigpdqyyerbdffujh`) via the anon key, so scrape pipelines
keep running from `helldock-app` while this site stays a read-only viewer.

## Pages

- `/` — team picker (12 VCT CN teams, form / W% / last 5)
- `/[teamSlug]` — full team dossier (map pool grid, tactical-signature radar,
  ACS-bar roster, form sparkline, recent matches, AI coach memo)
- `/players/[playerIgn]` — player dossier (radar/pizza percentile profile,
  similar players, agent×map grid, peer scatter, recent form)

## Stack

- Next.js 14.2 (App Router, server components)
- Supabase (Postgres + RLS, `anon` read on `pro_*` tables)
- Tailwind CSS 3.4
- Recharts 3.8

No scraping, no AI generation, no auth. Everything runs from cached data
in the `pro_*` tables. Page sizes: index 96 KB, team 202 KB, player 204 KB.

## Local dev

```bash
npm install
cp .env.example .env.local   # then fill in the Supabase URL + anon key
npm run dev                  # default :3000
```

## Deploy to Vercel

1. Push this directory to a new GitHub repo:
   ```bash
   gh repo create pro-scout-app --public --source=. --remote=origin --push
   ```

2. Import the repo on [vercel.com/new](https://vercel.com/new). Framework
   preset auto-detects as **Next.js** — no config changes needed.

3. Add the two env vars in Project Settings → Environment Variables:
   ```
   NEXT_PUBLIC_SUPABASE_URL=https://nhtkigpdqyyerbdffujh.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=<paste from .env.local>
   ```

4. Deploy. Future pushes to `main` auto-deploy.

## Updating data

Data lives in the shared `helldock` Supabase project. To refresh:

- Run the scrapers from `helldock-app`:
  ```bash
  cd ../helldock-app
  npx tsx scripts/scrape-vlr-event.mts
  npx tsx scripts/gen-narratives.mts
  ```
- The new data shows up on this site immediately (server components, no
  build cache).

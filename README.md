# AgentReadiness

Score any website for AI agent readiness in seconds, and get a ready-to-deploy `/llms.txt` draft.

**Live:** [agent-sites-five.vercel.app](https://agent-sites-five.vercel.app)

![AgentReadiness demo](docs/demo.gif)

## What it checks

Each URL gets 8 weighted checks, a score from 0 to 100 and recommendations ranked by impact.

| Check | Points |
|---|---|
| `/llms.txt` present | 25 |
| JSON-LD structured data | 15 |
| Clean, extractable content | 15 |
| `robots.txt` rules for AI bots | 10 |
| `sitemap.xml` | 10 |
| OpenGraph tags | 10 |
| Title + meta description | 10 |
| Canonical URL | 5 |

Signed-in users can watch a site and get an email when its score drops (daily Vercel cron).

## Stack

Next.js + TypeScript (Vercel) · FastAPI + Python 3.12 (Render) · Supabase (Postgres + magic-link auth) · Resend (alert emails)

## Run locally

```bash
# backend → http://localhost:8000
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload

# frontend → http://localhost:3000
cd frontend
npm install
npm run dev
```

### Environment variables

**`backend/.env`:** `SUPABASE_URL`, `SUPABASE_KEY` (service role), `CRON_SECRET`

**`frontend/.env.local`:**

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_API_URL` | Backend URL |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Browser Supabase client |
| `SUPABASE_URL`, `SUPABASE_KEY` | Server-only Supabase access (service role, never expose) |
| `CRON_SECRET` | Shared with backend; protects `/api/alerts` |
| `RESEND_API_KEY`, `RESEND_FROM_EMAIL` | Score-drop alert emails |
| `DODO_BASE_PAYMENT_LINK`, `DODO_PRO_PAYMENT_LINK` | Checkout links on `/pricing` |

## Tests

```bash
pytest tests/backend/          # backend
cd frontend && npm test        # frontend
```

CI runs lint, tests and a build on every push to `master`.

## Deploy

- **Frontend:** push to `master` and Vercel deploys it. Set the env vars above in the Vercel dashboard.
- **Backend:** Render, configured in [`backend/render.yaml`](backend/render.yaml).
- **Supabase auth:** add `<site-url>/auth/callback` to the allowed redirect URLs.

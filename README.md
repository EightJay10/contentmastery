# ContentOS — Content Management Dashboard

A full-stack content management dashboard built with Next.js 14, Tailwind CSS, and shadcn/ui. Features Instagram management, analytics, a content calendar, competitor tracking, and a news consolidator — all in a dark theme.

---

## Quick deploy to Vercel (recommended — 5 minutes)

Vercel is the fastest path. It's free, requires no server setup, and is made by the same team as Next.js.

### Step 1 — Get the code onto your machine

If you downloaded this as a zip, unzip it. Then open your terminal inside the `content-dashboard` folder:

```bash
cd content-dashboard
```

### Step 2 — Install dependencies

```bash
npm install
```

### Step 3 — Test it locally first (optional but recommended)

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). You should see the dashboard. Press `Ctrl+C` to stop.

### Step 4 — Push to GitHub

You need a GitHub account. If you don't have one, create one free at [github.com](https://github.com).

```bash
# Initialise git (only needed once)
git init
git add .
git commit -m "Initial commit — ContentOS dashboard"

# Create a new repo on GitHub first at https://github.com/new
# Then connect it (replace YOUR_USERNAME and YOUR_REPO_NAME):
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

### Step 5 — Deploy on Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with your GitHub account
2. Click **"Add New Project"**
3. Find your `content-dashboard` repo and click **"Import"**
4. Vercel auto-detects Next.js — leave all settings as-is
5. Click **"Deploy"**

That's it. In about 90 seconds you'll get a live URL like `https://content-dashboard-xyz.vercel.app`.

Every time you push a change to GitHub, Vercel redeploys automatically.

---

## Alternative: Deploy with Vercel CLI (no browser needed)

If you prefer the terminal:

```bash
# Install Vercel CLI globally
npm install -g vercel

# Deploy from the project folder
cd content-dashboard
vercel

# Follow the prompts:
# - Link to existing project? No
# - Project name: content-dashboard (or anything you want)
# - Which directory? ./  (press Enter)
# - Override settings? No

# For production deployment:
vercel --prod
```

---

## Alternative: Deploy to Netlify

1. Go to [netlify.com](https://netlify.com) and sign in
2. Drag and drop your project folder onto the Netlify dashboard

   **Or** connect via GitHub:
   - New site → Import from Git → GitHub → select your repo
   - Build command: `npm run build`
   - Publish directory: `.next`
   - Click Deploy

> Note: Netlify requires the `@netlify/plugin-nextjs` package for full App Router support. Run `npm install @netlify/plugin-nextjs` and add a `netlify.toml`:
> ```toml
> [[plugins]]
> package = "@netlify/plugin-nextjs"
> ```

---

## Run locally (development)

```bash
npm install
npm run dev
# → http://localhost:3000
```

## Build for production (preview before deploying)

```bash
npm run build
npm run start
# → http://localhost:3000 (production build)
```

---

## Project structure

```
content-dashboard/
├── app/
│   ├── layout.tsx          # Root layout with sidebar + header
│   ├── globals.css         # Dark theme CSS variables
│   ├── page.tsx            # Overview dashboard
│   ├── instagram/page.tsx  # Instagram Manager
│   ├── analytics/page.tsx  # Analytics with charts
│   ├── calendar/page.tsx   # Content Calendar
│   ├── competitors/page.tsx# Competitor Tracker
│   └── news/page.tsx       # News Consolidator
├── components/
│   ├── ui/                 # shadcn/ui primitives
│   └── layout/             # Sidebar, Header, shared components
├── lib/utils.ts            # cn() utility
├── tailwind.config.ts
├── next.config.js
└── CLAUDE.md               # Full technical documentation
```

---

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS + dark theme CSS variables |
| Components | shadcn/ui |
| Icons | lucide-react |
| Charts | recharts |
| Fonts | Syne (display) + DM Sans (body) |
| Deploy | Vercel (recommended) |

---

## Adding your own data

All pages currently use static placeholder data. See `CLAUDE.md` for conventions on:
- Connecting a real API (Metricool, Instagram Graph API, etc.)
- Adding new dashboard sections
- Swapping chart data for live sources

---

## Troubleshooting

**`npm install` fails** — make sure you're running Node.js 18 or later: `node --version`

**Build error on `next build`** — run `npm run lint` first to catch any TypeScript errors before deploying

**Fonts not loading** — the app imports Google Fonts via CSS. If you're behind a firewall, swap to `next/font/google` in `app/globals.css`

**Vercel build fails** — check the build logs in the Vercel dashboard. The most common cause is a missing environment variable or a TypeScript type error

---

## Need help?

Open the project in Claude and ask — the `CLAUDE.md` file gives full context on every decision made during setup.

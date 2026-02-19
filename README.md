# SaaS Agent Notes

**SaaS Agent Notes** is a static Next.js website that showcases a series of interviews and deep‑dives on building agentic SaaS products, AI architecture, and modern developer tooling.

The site includes:
- A browsable episode catalog with timestamps, guests, and notes
- A blog for longer-form writeups and summaries
- Host profiles and metadata for SEO
- Full static export deployment (Hostinger-friendly)

---

## 🚀 Quick Start

```bash
npm install
npm run dev
```

Visit `http://localhost:3000` to preview locally.

---

## 🗂️ Project Structure

- `app/` — Next.js App Router pages and routes
- `data/` — Episode, host, and blog metadata
- `components/` — UI components (cards, navigation, layout, etc.)
- `scripts/` — Utility scripts (YouTube scraping, validation)
- `public/` — Static assets and Netlify/Hostinger deployment config

---

## 🧠 Adding a New Episode

1. Scrape YouTube info (if needed):
   ```bash
   npx tsx scripts/scrape-playlist.ts
   ```
2. Validate current IDs:
   ```bash
   npx tsx scripts/validate-episodes.ts
   ```
3. Add the new record to `data/episodes.ts` at the TOP of the array.
4. Build and verify:
   ```bash
   npx tsx scripts/validate-episodes.ts && npm run build
   ```

---

## 🧪 Testing

Run Playwright E2E tests:

```bash
npx playwright test
```

---

## 🚀 Deployment

The project deploys via SSH/rsync.

```bash
npm run deploy
# or
./deploy.sh
```

---

## 🧩 Useful Commands

- `npm run dev` — Start dev server
- `npm run build` — Build static export
- `npm run lint` — Run ESLint
- `npm run deploy` — Build + deploy

---

## 🔍 Repo About (Suggested)

> Static Next.js site for the Agentic SaaS Talks series — a curated collection of AI agent architecture interviews, episode notes, and companion blog posts.
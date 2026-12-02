# Ghostweave Intel CRM

A field sales CRM for reps who sell brands into retail stores: accounts, contacts and reps,
route planning and visit logging, plus revenue, distribution, shelf share and promotion reports.

**Live demo:** https://ghostweaveintelcrm.netlify.app

## What's inside

```
canopycrm/          ← The app (single HTML file, no build step); this folder is what gets published
  index.html        ← Entire frontend: data, styles, logic
  netlify.toml      ← SPA routing
netlify.toml        ← Tells Netlify to publish canopycrm/
docs/               ← Build notes and an unused copy of the data module (not published)
```

## Deploy

Netlify is linked to this repo: every push to `main` deploys automatically.

## Stack

- Single HTML file — vanilla JS, Chart.js, no build tooling
- Netlify hosting
- Supabase (Canada Central) — planned for real data pipeline

## Roadmap

See [GitHub Issues](../../issues) for the full backlog.

## Data

The demo ships with **fictional** sample data inline in `index.html`: made-up brands, stores, people and
`.example` email addresses. Real client data (`.xlsx`, `.csv`) is gitignored and must never be committed.

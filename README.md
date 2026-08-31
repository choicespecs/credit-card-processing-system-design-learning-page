# Credit Card Processing System Design

An interactive, in-depth learning guide for designing a card payment
processing system — built for system design interview prep. Walks through
the authorization flow (cardholder → merchant → acquirer → network →
issuer), the double-entry ledger that money movement is recorded in,
idempotency and the payment state machine that make retries safe, clearing
and settlement, real-time fraud scoring inside the auth path, and the
dispute / chargeback lifecycle — each one built up from a naive first-pass
answer to a scaled, production-shaped version.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## Deployment

Pushing to `main` triggers the GitHub Actions workflow in
`.github/workflows/deploy-pages.yml`, which builds the site and publishes
`./dist` to GitHub Pages. In the repo settings, set **Pages → Build and
deployment → Source** to **GitHub Actions**.

## Structure

- `src/content/subsystems/*.md` — one Markdown file per subsystem, with
  frontmatter (`title`, `category`, `order`, `techChoices`, …).
- `src/data/diagrams/*.json` — the interactive diagram for each subsystem,
  keyed by the subsystem's file name, with `basic` / `scaled` / `advanced`
  tiers. `high-level-design.json` is the single untiered overview diagram
  on the Requirements page.
- `src/pages/` — the home page, Requirements & Data Flow, Interview Prep,
  and the dynamic `subsystems/[slug]` route.

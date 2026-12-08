# MyMeridian

**Shopify tells you what you sold. MyMeridian tells you what you kept.**

MyMeridian is a profit-analytics app for Shopify stores. For every order it
works out what the store actually made after the costs that usually stay
invisible: cost of goods, shipping, Shopify and payment fees, refunds, and
overhead. The result is a per-order profit number the merchant can trace back
to its inputs, not a dashboard estimate.

## What it does

- **Per-order profit** — revenue minus COGS, shipping, transaction fees,
  refunds, and allocated overhead, calculated order by order and rolled up
  into daily and period views.
- **Cost tracking with history** — product costs are versioned, so a cost
  change takes effect from the date it really happened, and past periods can
  be restated with a record of what changed instead of being silently
  rewritten.
- **Ad spend and shipping costs** — ad-platform spend and carrier shipping
  costs are ingested and allocated across the orders they belong to.
- **Billing built in** — plan resolution, feature gating, and usage metering
  run through Shopify's Billing API.

## Engineering principles

- **Auditable by default.** Every profit figure traces back to the order,
  the line items, and the cost records that produced it.
- **A missing cost never becomes a zero.** When a product has no recorded
  cost, the engine flags the order's profit as based on missing or modeled
  data instead of treating the cost as $0 and overstating profit.
- **Read-only Shopify access.** The app requests only `read_*` scopes
  (`read_orders`, `read_products`, `read_fulfillments`, `read_inventory`,
  `read_reports`). It never writes to a store.
- **Integer money math.** All money in the profit engine is integer
  arithmetic — cents for prices and fees, ten-thousandths for unit costs —
  because floating-point dollars drift across tens of thousands of line
  items.

## Tech stack

- **Frontend:** React 19 with React Router 7 (framework mode), embedded in
  the Shopify admin via App Bridge
- **Backend:** TypeScript on Node 20, Shopify API
  (`@shopify/shopify-app-react-router`, `@shopify/shopify-api`)
- **Database:** PostgreSQL with Prisma — 33 models, 23 migrations
- **Jobs:** BullMQ on Redis for sync, backfill, and profit recalculation
- **Testing:** Vitest — 92 test files covering the profit engine, ingestion,
  billing, and webhook handling
- **Deployment:** Docker image with a Fly.io configuration

## How it fits together

Shopify data arrives two ways: webhooks for live events (orders,
fulfillments, checkouts, app lifecycle, and the mandatory GDPR topics) and a
backfill sync that pages through a store's history. Both feed the same
ingestion path, which normalizes orders, products, and costs into
PostgreSQL. The profit engine (`app/engine`) is a set of pure TypeScript
modules — money, cost history, tax, bundles, and profit — that compute
per-order results from those records, bucketing days in the merchant's own
timezone. When a cost changes, recalculation jobs are queued on BullMQ and
the affected periods are restated. The embedded React app reads the computed
results; it never recalculates in the browser.

## Repository layout

| Path | What it is |
| --- | --- |
| `app/routes` | Embedded app screens and webhook endpoints |
| `app/engine` | The profit engine: money, costs, tax, bundles, profit |
| `app/lib` | Ingestion, sync, billing, backfill, and restatement logic |
| `app/queue` | BullMQ / Redis job queues |
| `prisma` | Database schema (33 models) and migrations |
| `site` | Static marketing site |
| `listing` | App Store listing assets |

## Running it locally

You need a Shopify Partner account, a development store, Node 20+, and a
local PostgreSQL database.

```bash
npm install
createdb meridian
cp .env.example .env   # set DATABASE_URL; generate an encryption key with: openssl rand -base64 32
npm run db:migrate
npm run shopify:dev    # links the app, opens a tunnel, injects Shopify credentials
```

Tests and checks:

```bash
npm test           # unit tests (Vitest)
npm run typecheck  # TypeScript, no emit
npm run ci         # typecheck + coverage + production build
```

## Project status

MyMeridian is pre-launch. The app is built end to end — embedded UI, billing
enforcement, GDPR webhooks, ingestion, and the profit engine — and is
exercised against development stores. It has not yet been submitted to the
Shopify App Store. The longer internal documents in this repo
(`DEPLOY_PLAN.md`, `SUBMISSION.md`) track the submission checklist in
detail.

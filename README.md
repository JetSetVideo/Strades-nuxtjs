<p align="center">
  <img src="public/brand/strades-wordmark.png" alt="Strades" width="420">
</p>

# Strades — frontend

**Strades is a social trading desk in paper trading:** you follow markets, test ideas with simulated orders, make
scored price calls, talk with other traders, and direct an AI avatar that the server learns from what you do.
This repository is the Nuxt frontend; the Django API lives in a separate, private repository.

> **Paper trading only.** No real money moves and no order is executed on a market. Nothing in this app or this
> repository is investment advice.

- Website: **https://www.strades.info**
- Project page: https://maximilien-pelletier.vercel.app/en/strades

---

## Status

**MVP, closed beta.** What is designed but not built is listed under [Roadmap](#roadmap-not-built), never described
as working. Every number on screen carries a source chip (`<UISourceChip>`): the user's own data, a paper order,
sample data, a simulated tick, or a call that is still pending.

## Five user jobs

Everything in the app serves one of five jobs.

| Job | Path through the app |
|---|---|
| **Trade** | Prices → asset page → paper order → Wallet / History |
| **Predict** | Markets › Predict or an asset page → call → pending → scored |
| **Communicate** | Chat dock, News, articles: discuss, share, comment |
| **Review** | Wallet dock and Lab dock: wallets, bots, strategies |
| **Direct the avatar** | Drawer → You / Profile, Insights, Settings |

## The idea

One bet: **the best market predictions come from groups of people, not from isolated individuals or opaque
algorithms.**

1. **Centralise** — trading platforms feed one wallet view; balances, positions and histories roll into a single
   allocation that always sums to 100 %.
2. **Profile** — interactions (pages, reads, shares, calls, paper trades, strategies followed) are sent in batches
   (`composables/useTracking.ts` → `POST /api/auth/tracking/batch/`) and rolled up **server-side** into a behaviour
   profile.
3. **Avatar** — the backend computes the avatar (`GET /api/v1/intelligence/me/`); the frontend reads it through
   `composables/useIntelligence.ts` and shows it on `/profile` (`<IntelligenceAvatar>`, `<IntelligenceMirror>`).
   The in-browser "training" buffer (`stores/training.ts`) is a **simulated** animation (random reward, in memory,
   reset on reload), not the user's model.
4. **Swarm** — avatars and agents plug into other users' strategies (`/agents`, `/creator`; saved via
   `/api/v1/settings/plugs/`). The swarm vector is the weighted sum of plugged opinions, normalised to 100 %
   (`stores/opinions.ts`).
5. **Paper-trade everything** — paper orders are logged so you can review "what would have happened". Two ledgers
   exist: the browser ledger (`stores/paper.ts`, per-user localStorage) and the server portfolio
   (`<WalletHandTrade>` → `POST /api/v1/portfolio/trade/`); see [Data.md](./Data.md) §3.
6. **Read the news together** — the backend serves news with comments, reactions and shares; the `/news` workspace
   still stores its own interactions locally ([Todo.md](./Todo.md) 40.6).

## Features

- **Market and company intelligence** — prices, company data, and the links between companies, suppliers, clients and
  competitors; asset pages carry a supply-chain tree and a world map.
- **Articles with context** — news and posts tagged with topic, political/economic leaning, sentiment, controversy and
  the author's allocation; these feed each user's opinion profile (`stores/opinionProfile.ts`).
- **100 % allocation engine** — `fiat + crypto + stocks + commodities = 100 %`. Moving one class redistributes the
  difference across the other three in proportion to their share; sliders squeeze, they never just add
  (`stores/allocation.ts`).
- **Strategy creator** (`/creator`) — wire conditions, actions, data sources and other users' avatars; strategies are
  saved and backtested on the server (`/api/v1/strategies/`, `…/backtest/`).
- **Messaging** — conversations, reactions and shared context (`/chat`, `/conversations/[id]`). Bot users seeded by
  the backend give a new user people to talk to.
- **Arena, quests, leaderboard** — a game layer for progressing with the pack (`/arena`, `/quest`, `/leaderboard`).
- **Living navigation** — the five dock icons are small live components (Design.md §2); secondary data shapes the UI
  (volatility → animation speed, geopolitical stress → ambient hue, risk tolerance → border radius).

## How it works today

- **Boot**: data is loaded once in `plugins/00.dataPipeline.ts` (server + client); Pinia stores are the source of truth.
- **Freshness = REST polling + synthetic ticks.** Quotes are re-fetched through the Nuxt server route
  `/api/market/quotes`, notifications on an interval (`stores/notifications.ts`); the remaining motion is synthetic
  ticks started after hydration. There is **no WebSocket feed** yet ([Roadmap](#roadmap-not-built)).
- **API**: the Django REST backend at `/api/v1/…`, auth at `/api/auth/…` (JWT, refresh token in an httpOnly cookie).
  Nuxt proxies `/api/auth/**` to the backend.

## Tech stack

| Layer | Choice (versions from `package.json`) |
|---|---|
| Framework | Nuxt 4.6, server-side rendering |
| UI | Vue 3.5 (Composition API), Nuxt UI 4 |
| State | Pinia 3 |
| Charts | D3 7, Canvas / SVG |
| Language | TypeScript 5.9 |
| Tasks / runtime | Deno tasks (`deno.json`, `nodeModulesDir: auto`), Node-compatible |
| Tests | Vitest 4 (unit, `tests/`); Deno scripts in `e2e/` drive the real UI with playwright-core in system Chrome |
| Backend (separate repo) | Python, Django 4.2, Django REST Framework, Simple JWT, PostgreSQL — 12 Django apps |

## Run it locally

Requires [Deno 2](https://deno.com) and the Strades backend running (default `http://localhost:8000`), or demo mode.

```bash
deno install          # install npm dependencies into node_modules
deno task dev         # nuxt dev → http://localhost:3000
deno task test        # vitest run
deno task build       # nuxt build
deno task e2e:journey # UI journey in system Chrome (needs the dev server and the backend)
```

Environment variables (all optional):

| Variable | Default | Purpose |
|---|---|---|
| `NUXT_PUBLIC_API_BASE` | `http://localhost:8000` | Django API base URL |
| `NUXT_API_PROXY_TARGET` | the API base | where the Nuxt server proxies `/api/auth/**` when it reaches the API on another address |
| `NUXT_PUBLIC_DEMO_MODE` | `false` | `true` bypasses auth so the UI runs without a backend |
| `NUXT_PUBLIC_GOOGLE_CLIENT_ID` | empty | Google Sign-In |
| `NUXT_DEVTOOLS` | off | `1` enables Nuxt DevTools |

## Project structure

```
pages/        39 page files: prices, trade, predict, wallet, creator, chat, news, arena, profile, …
components/   about 200 Vue components; components/UI/ holds the shared pieces (SourceChip, ValueTree, EmptyState, …)
stores/       Pinia stores: allocation, opinions, paper ledger, notifications, training (simulated), …
composables/  tracking, intelligence, portfolio, settings, …
plugins/      00.dataPipeline.ts — boot data and synthetic ticks
server/api/   Nuxt server routes: market quotes and history, prediction markets
utils/        routes.ts — the page registry (areas, dock tabs, drawer groups, labels); format.ts
public/       brand assets and sample JSON data
tests/        Vitest unit tests
e2e/          Deno UI journeys: journey.ts, crawl.ts, twousers.ts
```

## Documentation map

| File | Owns |
|---|---|
| [README.md](./README.md) | What it is, five jobs, run, this map |
| [Structure.md](./Structure.md) | Architecture, boot pipeline, store layout, component folder rules |
| [Design.md](./Design.md) | Brand, dock icons (§2), menu and areas (§10), living-UI rules (data → form, colour, motion) |
| [Data.md](./Data.md) | Data contracts: JSON files and endpoints each store reads, paper ledgers |
| [Components.md](./Components.md) | Component notes by job |
| [CodingAgent.md](./CodingAgent.md) | Algorithms that exist (allocation, swarm, paper engine) and the roadmap |
| [Todo.md](./Todo.md) | Done / open ledger, latest phase first |
| `utils/routes.ts` | The page registry |

Where to start: **new contributor** → this file, `utils/routes.ts`, Structure.md · **designer** → Design.md, then
Components.md · **building a page** → register it in `utils/routes.ts`, follow the Structure.md folder rules, reuse
`components/UI/`, `utils/format.ts` and `composables/usePrimarySettings.ts`.

## Roadmap (not built)

From [CodingAgent.md](./CodingAgent.md) § Roadmap — designed, not implemented:

- **Real-time feed** — WebSocket batching, WebWorker force layout, automatic SVG → Canvas swap above 500 nodes.
- **Predictive pre-fetching** — a Markov model in a WebWorker that fetches the next page's data before the click
  (`stores/prefetch.ts` exists but has no caller).
- **Friend small multiples** — compare your leaning with your five closest friends on the profile page.
- **News interactions on the server** — move `/news` comments and reactions to the backend API (Todo 40.6).

## Links

- Strades: https://www.strades.info
- Project page: https://maximilien-pelletier.vercel.app/en/strades
- Author: Maximilien Pelletier ([JetSetVideo](https://github.com/JetSetVideo))

<div align="center">

<img src="docs/images/banner.png" alt="Kart: the trust layer for AI agents that spend money. Every purchase lands on one lane: pays on its own up to $30, asks you first up to $50, never above." width="100%">

<br>

[![License: MIT](https://img.shields.io/badge/License-MIT-0B5ED7.svg)](LICENSE)
[![PayPal Sandbox](https://img.shields.io/badge/PayPal-Sandbox-002991?logo=paypal&logoColor=white)](#paypal-is-the-core)
[![Claude](https://img.shields.io/badge/Agent-Claude-D97757?logo=claude&logoColor=white)](#ai-in-kart)
[![MCP server](https://img.shields.io/badge/MCP-server-000000?logo=modelcontextprotocol&logoColor=white)](#any-ai-agent-can-shop-through-kart)
[![Channel3](https://img.shields.io/badge/Products-Channel3-111111)](#channel3-the-whole-market-checked-twice)
[![AG Studio](https://img.shields.io/badge/Insights-AG%20Studio-003264)](#insights-ag-studio)
[![Render](https://img.shields.io/badge/Hosted%20on-Render-000000?logo=render&logoColor=white)](#deploy-to-render)
[![Next.js 15](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![Postgres](https://img.shields.io/badge/Postgres-Neon-34D59A?logo=postgresql&logoColor=white)](#storage)

**[Live demo](https://kart-app-cmez.onrender.com)** · **[Pitch (PDF)](docs/Kart_Pitch.pdf)** · **[For judges](#for-judges-check-the-whole-flow)** · **[Security](SECURITY.md)**

</div>

<p align="center"><sub>Built for the PayPal AI Hackathon 2026 with</sub></p>

<p align="center">
  <a href="https://developer.paypal.com"><picture><source media="(prefers-color-scheme: dark)" srcset="public/brand/paypal-logo-white.png"><img src="public/brand/paypal-logo.png" alt="PayPal" height="32"></picture></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://trychannel3.com"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/logos/channel3-dark.svg"><img src="docs/images/logos/channel3-light.svg" alt="Channel3" height="28"></picture></a>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.ag-grid.com"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/logos/ag-grid-dark.svg"><img src="docs/images/logos/ag-grid-light.svg" alt="AG Grid" height="40"></picture></a>
</p>



---

**Kart lets any AI agent shop for you without handing it your wallet.** Your rules decide what gets paid. PayPal moves the money straight to the store. If anything goes wrong, the **Kart Guarantee** pays you back first and settles with the store itself.

It works with Kart's own chat agent, and with the agent you already use: Claude Desktop, Claude.ai, ChatGPT, Cursor or any MCP client.

> **Try it in two minutes:** open the [live demo](https://kart-app-cmez.onrender.com), or connect the agent you already use through [Kart's MCP server](#any-ai-agent-can-shop-through-kart). If Kart is useful to you, a ⭐ helps other people find it.

<p align="center">
  <img src="docs/images/outcomes.png" alt="Three purchases, three outcomes: $17.95 socks bought on their own, $44.99 earbuds waiting for the shopper's OK, $89.95 shoes blocked with no money moved" width="100%">
</p>

## Contents

- [Built with](#built-with)
- [Why Kart](#why-kart)
- [Screenshots](#screenshots)
- [How it works](#how-it-works)
- [Any AI agent can shop through Kart](#any-ai-agent-can-shop-through-kart)
- [Channel3: the whole market, checked twice](#channel3-the-whole-market-checked-twice)
- [PayPal is the core](#paypal-is-the-core)
- [Insights (AG Studio)](#insights-ag-studio)
- [AI in Kart](#ai-in-kart)
- [Security](#security)
- [Getting started](#getting-started)
- [For judges: check the whole flow](#for-judges-check-the-whole-flow)
- [Project structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## Built with

<table>
  <tr>
    <td width="180" align="center"><a href="https://developer.paypal.com"><picture><source media="(prefers-color-scheme: dark)" srcset="public/brand/paypal-logo-white.png"><img src="public/brand/paypal-logo.png" alt="PayPal" height="30"></picture></a></td>
    <td><b>PayPal</b> moves every dollar: Orders v2 and the JS SDK for checkout in the chat, Vault for one-tap and auto-buy, Payouts and Refunds for the Kart Guarantee, Partner Referrals for stores, the Agent Toolkit for tracking, and verified webhooks. <a href="#paypal-is-the-core">How Kart uses PayPal →</a></td>
  </tr>
  <tr>
    <td width="180" align="center"><a href="https://trychannel3.com"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/logos/channel3-dark.svg"><img src="docs/images/logos/channel3-light.svg" alt="Channel3" height="24"></picture></a></td>
    <td><b>Channel3</b> gives agents the whole market: every store selling the exact product, the cheapest one in stock, a live price check right before PayPal charges, and search by photo. <a href="#channel3-the-whole-market-checked-twice">How Kart uses Channel3 →</a></td>
  </tr>
  <tr>
    <td width="180" align="center"><a href="https://www.ag-grid.com"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/logos/ag-grid-dark.svg"><img src="docs/images/logos/ag-grid-light.svg" alt="AG Grid" height="36"></picture></a></td>
    <td><b>AG Studio</b> (AG Grid) powers Insights: what every agent bought, what Kart stopped, what you saved, a custom guardrail widget, and Ask Kart AI on the Studio Agent Framework. <a href="#insights-ag-studio">How Kart uses AG Studio →</a></td>
  </tr>
  <tr>
    <td width="180" align="center"><a href="https://www.anthropic.com/claude"><img src="docs/images/logos/claude.svg" alt="Claude" height="30"></a><br><b>Claude</b></td>
    <td><b>Claude</b> runs the shopping agent and checks damage photos, and Kart's MCP server lets any agent (Claude Desktop, ChatGPT, Cursor) shop under the same rules. <a href="#ai-in-kart">AI in Kart →</a></td>
  </tr>
  <tr>
    <td width="180" align="center"><a href="https://render.com"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/logos/render-dark.svg"><img src="docs/images/logos/render-light.svg" alt="Render" height="28"></picture></a><br><b>Render</b></td>
    <td><b>Render</b> hosts the live demo: one web service built from <code>render.yaml</code>, with a health check on <code>/api/status</code>. <a href="#deploy-to-render">Deploy to Render →</a></td>
  </tr>
  <tr>
    <td width="180" align="center"><b>Also used</b></td>
    <td>Next.js 15, React 19, TypeScript and Tailwind CSS for the app; Neon Postgres for storage; Clerk for sign-in; the Model Context Protocol (MCP) for agent access.</td>
  </tr>
</table>

## Why Kart

AI agents can already browse, compare and check out. People still won't let them spend: **52% of shoppers aren't comfortable letting an AI agent buy for them**, and losing control is the top fear. Spending limits and easy refunds are what would change their mind (Checkout.com consumer survey, December 2025).

| | Without Kart | With Kart |
|---|---|---|
| **Limits** | An agent can buy nothing, or anything | Pays on its own up to your limit, asks above it, never past your max or monthly cap |
| **Many agents** | Each agent needs its own card and its own trust | One set of rules for every agent, and each agent gets a smaller budget of its own |
| **Price** | Buys from the first store it finds, at a price that may be stale | Buys from the cheapest store and re-checks the live price right before paying |
| **When it goes wrong** | You fill in a dispute form | Paid back first through PayPal; Kart deals with the store |
| **Visibility** | No record of what agents did | Every step in a live trace, every decision in a trail, every dollar in Insights |

## Screenshots

These screenshots show a demo account with sample orders. The product pictures in them are illustrations; the live app shows each store's real product photos from Channel3.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/chat.png" alt="Kart chat: the live trace shows each real step (search, pick, live price check, rules, PayPal charge, store paid) above three product picks and the order card">
      <p><b>Watch it work.</b> Every step in the trace is an event Kart actually logged: search, best pick, live price re-check, your rules, the PayPal charge and the store payment.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/home.png" alt="Kart home with the Rule Lane: this month's purchases as pins on a green, amber and red lane">
      <p><b>Where your money can go.</b> The Rule Lane shows your limits as three zones, with this month's purchases as pins.</p>
      <img src="docs/images/agents.png" alt="Connected agents: per-agent permissions, monthly budget and key expiry">
      <p><b>Connected agents.</b> Each agent gets its own key, budget and expiry, and can't pay on its own unless you allow it.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/insights.png" alt="Insights dashboard built with AG Studio: spend, savings, money paid back, spend by store and every order with its PayPal transaction">
      <p><b>Insights (AG Studio).</b> What your agents bought, what Kart stopped, what you saved, and every PayPal transaction. Ask Kart AI about it.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/store.png" alt="Store dashboard: paid orders from AI shoppers, ship with tracking, Kart fee and returns">
      <p><b>Store dashboard.</b> Orders arrive already paid. The store adds tracking, which Kart adds to the PayPal transaction.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/landing.png" alt="Kart landing page: An AI that shops for you and can't overspend">
      <p><b>Landing page.</b> One-click demo sign-in for judges, or sign in with Clerk.</p>
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/orders.png" alt="My orders and spending: today's spend, monthly cap, Kart Guarantee credits and spending rules">
      <p><b>Orders and spending.</b> Net spend against your cap, money paid back, and every order with tracking.</p>
    </td>
  </tr>
</table>

## How it works

```mermaid
sequenceDiagram
    autonumber
    actor S as Shopper
    participant A as AI agent<br/>(Kart chat, Claude Desktop, ChatGPT…)
    participant K as Kart
    participant C as Channel3
    participant P as PayPal
    participant St as Store

    S->>A: "Buy me running socks under $20"
    A->>K: search_products (MCP or Kart chat)
    K->>C: Search every store, compare offers
    C-->>K: Same product at 4 stores, cheapest $17.95
    A->>K: buy_product
    K->>C: Re-check the live price and stock
    K->>K: Check rules: shopper's limits + this agent's budget
    alt Under the auto-buy limit
        K->>P: Charge saved PayPal (Vault)
        P-->>St: Store paid
        K-->>A: bought
    else Between the limit and the max
        K-->>S: Approval card: Confirm & pay
        K-->>A: waiting_for_you
    else Over the max or the monthly cap
        K-->>A: blocked (no money moves)
    end
    St->>K: Ship + tracking
    K->>P: Tracking added to the PayPal transaction
    S->>K: "It arrived damaged" + photo
    K->>K: Claude checks the photo, fraud score
    K->>P: Refund or Payout to the shopper first
```

The rules are enforced in Kart's server code, not in the prompt. No agent, and no prompt, can approve a purchase, raise a limit or see the shopper's PayPal details.

## Any AI agent can shop through Kart

Kart is an MCP server (streamable HTTP, stateless JSON), so Claude Desktop, Claude.ai, ChatGPT, Cursor or any MCP client can shop through it. In the app, open **Connected agents**, choose what the agent may do, and click **Create key**.

| Tool | What it does |
|---|---|
| `search_products` | Searches real stores through Channel3. Results never go over your max price per item. |
| `get_my_rules` | Your limits, this month's spend, and this agent's own permissions and budget. |
| `buy_product` | Applies your rules and the agent's. Returns `bought`, `waiting_for_you` (with a link to confirm in Kart) or `blocked`. |
| `check_purchase` | Whether you confirmed a purchase that was waiting for you. |
| `list_orders` | Your orders with tracking and any money paid back. |

**Each agent gets less than you (least privilege):**

- **Can ask to buy**, or search and read only.
- **Can pay on its own:** off by default, so every purchase waits for your OK.
- **Its own monthly budget**, never above your monthly cap, with a spend bar per agent.
- **Keys expire** after 7, 30 or 90 days. Disconnect one agent, or all of them, instantly.

**Claude Desktop:** copy the config from the Connected agents page into `claude_desktop_config.json` (it runs `npx mcp-remote` and sends the key in a header), then restart Claude. Try: *"Use Kart to buy me running socks under $20."*

**Claude.ai, ChatGPT:** add your deployed Kart URL as a custom connector (`APP_URL` must be the public URL).

Endpoint: `POST /api/mcp` with `Authorization: Bearer <key>`.

## Channel3: the whole market, checked twice

- **Every store for the same product.** Channel3 returns every store selling the exact product (`offers[]`). Kart buys from the cheapest one in stock and shows "Cheapest of N stores, saves $X".
- **A live check right before PayPal charges.** Kart fetches the product again (`GET /v1/products/{id}`) before every payment: PayPal checkout, one-tap, auto-buy and MCP agents. If the price went up, Kart stops and nothing is charged. If it's out of stock, Kart stops.
- **Search by photo** with `POST /v1/image-search`.
- **Attribution and disclosure:** Kart sends `x-user-id`, and shows a disclosure when a brand pays a commission.

## PayPal is the core

| PayPal capability | What Kart uses it for | Code |
|---|---|---|
| Orders v2 + JS SDK buttons (PayPal, Pay Later) | Checkout in the chat, paying the store as the payee | `lib/paypal.ts`, `components/ChatCards.tsx` |
| Vault (save PayPal with the first order) | One-tap and auto-buy within the shopper's rules | `lib/paypal.ts` (`createOrder({ saveToVault })`, `chargeVault`) |
| Payouts | Kart Guarantee money back, and paying the store at once when Kart captured the payment | `lib/paypal.ts` (`createPayout`), `lib/orders.ts` |
| Refunds | Undo within 10 minutes, damaged items, price drops | `lib/toolkit.ts` (`refund`) |
| Partner Referrals | Stores connecting their PayPal business account | `app/api/stores/paypal/connect` |
| Agent Toolkit | Shipment tracking on the PayPal transaction, refunds, read tools for Claude | `lib/toolkit.ts`, `app/api/paypal/ship` |
| Webhooks (signature verified) | Keeping order and payout state in sync | `app/api/paypal/webhook` |

Everything runs on the PayPal sandbox, so every payment, payout and refund can be checked in the sandbox accounts.

## Insights (AG Studio)

**Insights** is an AG Studio dashboard built from Kart's own data:

- **Spending:** net spent, orders, money saved by comparing stores, money paid back, spend by store, how PayPal was used, and every order with its PayPal transaction.
- **Agent decisions:** what each agent asked for, what Kart did (bought on its own, bought after your OK, blocked, stopped by the live check) and which rule decided.
- **A custom "Kart guardrail" widget:** this month's spend against the cap, with the three zones and how often the rules stopped an agent.
- **Ask Kart AI:** a custom Kart agent on the AG Studio Agent Framework answers questions about spending and rules, and hands dashboard edits to Studio's built-in agents. It runs on Claude through a server-side adapter (`components/insights/claudeAdapter.ts` → `/api/ai/studio`), so the API key never reaches the browser. It has no tool that can change a rule.

## AI in Kart

- **Claude** runs the shopping agent (`lib/agent.ts`): understands the request, searches, compares, explains its picks and calls tools. The text it writes before a tool becomes the first step of the live trace.
- **Live trace** (`lib/trace.ts`): every step shown while Kart works comes from a real decision-trail event, so the trace and the record always match.
- **Claude vision** (`lib/vision.ts`) checks damage photos against the ordered product. With the fraud score (`lib/fraud.ts`), low-risk claims are paid back at once and the rest go to the store for review.
- **MCP server** (`lib/mcp.ts`): other companies' agents shop through the same rules.

## Security

Kart moves money, so it's built like a payments app:

- **Money decisions happen on the server.** Prices come from Channel3, never from the browser or the agent. A purchase needs a signed, single-use, 10-minute confirmation bound to the product and exact price, and the AI has no tool that can create one. If the live price went up, Kart refuses to charge.
- **Agent keys:** 192-bit random keys, only a SHA-256 hash is stored, shown once. Per-key and per-IP rate limits, request and batch size caps, budgets checked before every purchase.
- **Sessions and requests:** HMAC-signed httpOnly sessions that expire after 30 days, never signed with a default secret in production; a cross-site request check on every change; strict input checks (a malformed or out-of-range limit is rejected, never stored); security headers (no framing, `nosniff`, strict referrer policy, HSTS in production).
- **Webhooks and stores:** PayPal webhooks need a valid signature. Stores prove they own their domain (DNS TXT or a file on the site), Kart never fetches private network addresses, and a store only sees its own orders.
- **Private data stays private:** each shopper's data is separate, photos open only for the shopper who added them, and PayPal tokens and the shopper's email never reach the browser or a store.
- **Nothing disappears:** every write reaches Postgres before the response returns. If a write fails, the shopper sees an error instead of a false success.

## Getting started

Requires Node 22.

```bash
git clone https://github.com/Naveed-CoLab/Kart-App.git
cd Kart-App
npm install --legacy-peer-deps
cp .env.example .env.local      # Windows: copy .env.example .env.local
# fill in the keys (see .env.example)
npm run dev                     # http://localhost:3000
```

If a key is missing, a yellow "Finish setup" bar says which one.

| Variable | Needed for |
|---|---|
| `ANTHROPIC_API_KEY` | The Claude agent, photo checks and Ask Kart AI |
| `CHANNEL3_API_KEY` | Product search, offers and live price checks |
| `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET` | PayPal sandbox payments, Vault, Payouts, Refunds |
| `STORE_PAYPAL_EMAIL`, `SHOPPER_PAYPAL_EMAIL` | The sandbox store that gets paid, and the fallback for money back |
| `PAYPAL_WEBHOOK_ID` | Verifying PayPal webhooks (after deploying) |
| `DATABASE_URL` | Postgres. Required when deployed; locally Kart can use `.data/` |
| `APPROVAL_SECRET` | Signing sessions and confirmations (32+ random characters) |
| `APP_URL` | The public URL, for PayPal return links and MCP connectors |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` | Optional Clerk sign-in |
| `AG_STUDIO_LICENSE_KEY` | Optional: removes the AG Studio trial watermark |

### PayPal sandbox setup (one time)

1. On developer.paypal.com → **Testing tools → Sandbox accounts**, create a **Personal** account (the shopper) and two **Business** accounts (Kart, which owns the app, and the store).
2. In your sandbox app → **Features**, turn on **Payouts** and **Save payment methods** (Vault).
3. Copy the Client ID and Secret into `.env.local`, and the store's and shopper's emails into `STORE_PAYPAL_EMAIL` and `SHOPPER_PAYPAL_EMAIL`.
4. After deploying, add a webhook to `https://YOUR-APP/api/paypal/webhook` for `PAYMENT.CAPTURE.COMPLETED`, `PAYMENT.CAPTURE.REFUNDED`, `PAYMENT.PAYOUTSBATCH.SUCCESS` and `VAULT.PAYMENT-TOKEN.CREATED`, and put its ID in `PAYPAL_WEBHOOK_ID`.

### Storage

With `DATABASE_URL`, everything (orders, chats, rules, agent keys, photos) is stored in Postgres, for example a free [Neon](https://neon.tech) database. Without it, Kart saves to `.data/` on your computer; the first time it starts with a database, it imports `.data/` automatically. `/api/status` shows which storage is active.

### Deploy to Render

1. In Render: **New → Blueprint**, pick this repo. `render.yaml` sets the build, start command and health check.
2. Fill in the secret variables, including `DATABASE_URL`, and set `APP_URL` to the Render URL. Render's disk is wiped on every restart, so the database is required there.

## For judges: check the whole flow

### Try it

**Live demo: [kart-app-cmez.onrender.com](https://kart-app-cmez.onrender.com)**

The demo runs on Render's free plan, so the first visit can take up to a minute to wake up. To run Kart yourself, see [Getting started](#getting-started).

Everything runs on the **PayPal sandbox**; no real money moves.

1. **Shopper:** open the [live demo](https://kart-app-cmez.onrender.com) → **Try the demo without an account**. Ask *"Buy me running socks under $20"* and watch the trace. Ask for something around $45 to see the approval card, and for $90 shoes to see the block.
2. **Pay:** the first payment opens PayPal: log in with the sandbox shopper account and keep "Save PayPal for one-tap" on. After that, **Confirm & pay** charges with no popup.
3. **Any agent:** **Connected agents** → create a key → paste the config into Claude Desktop.
4. **Store:** sidebar → **Switch to the store side** → **Open the demo store**. Mark an order shipped with a tracking number.
5. **Guarantee:** in the chat, attach a photo and say the item arrived damaged.
6. **PayPal:** log in at sandbox.paypal.com to see each payment, payout and refund.

**Sandbox logins:** judges will find the sandbox shopper and store logins in the Devpost submission's testing instructions. They aren't published here, so the demo accounts stay usable. Running your own copy? Create your own sandbox accounts (see [PayPal sandbox setup](#paypal-sandbox-setup-one-time)).

### Scope today

Kart pays stores through PayPal: the store is the payee, or Kart's sandbox merchant pays the store at once with Payouts. The order on the store's own website is simulated in sandbox (`lib/storeCheckout.ts`), because sandbox money can't buy real goods. Channel3's checkout API is announced but not yet available; once it is, Kart can place the order at the cheapest store automatically.

## Project structure

```
app/
  page.tsx                 Landing page
  shop/ chat/ orders/      Shopper app (chat, orders and spending)
  agents/                  Connected agents (MCP keys and permissions)
  insights/                AG Studio dashboard
  store/                   Store dashboard and onboarding
  api/                     Route handlers: chat, rules, orders, PayPal, MCP, stores, webhooks
components/                Chat cards, Rule Lane, sidebar, Insights widgets
lib/
  agent.ts  prompt.ts      Claude agent loop and tools
  mcp.ts  agentKeys.ts     MCP server and per-agent permissions
  guard.ts  orders.ts      Spending rules, checkout, Guarantee
  paypal.ts  toolkit.ts    PayPal REST and Agent Toolkit
  channel3.ts              Product search, offers, live checks
  db.ts  pg.ts  files.ts   Storage (Postgres or local files)
  trace.ts                 Live trace built from real events
docs/                      Pitch (Markdown and PDF) and README screenshots
.github/workflows/ci.yml   Build check (runs where GitHub Actions is enabled)
```

**Stack:** Next.js 15 · React 19 · TypeScript · Tailwind CSS v4 · Claude (Anthropic SDK) · PayPal REST, JS SDK and Agent Toolkit · Channel3 · AG Studio · Postgres (Neon) · Render · Clerk · Wedges · Lucide

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md), and report security problems privately as described in [SECURITY.md](SECURITY.md).

## License

Kart's source code is released under the [MIT License](LICENSE). Copyright (c) 2026 Naveed Ahmed.

Third-party parts keep their own terms:

- **Dependencies** (Next.js, React, the Anthropic SDK, the PayPal SDKs and Agent Toolkit, Clerk, `pg` and others) are installed from npm under their own licenses.
- **AG Studio / AG Grid:** `ag-grid-community` is MIT. `ag-studio` is a commercial AG Grid product; it runs with a trial watermark unless you set your own `AG_STUDIO_LICENSE_KEY`.
- **Company logos:** the PayPal logos in `public/brand/` and the Channel3, AG Grid, Claude and Render logos in `docs/images/logos/` belong to their owners and are used only to credit the services Kart is built on. They are not covered by the MIT License.
- **PayPal brand assets** in `public/brand/` belong to PayPal and are used under PayPal's brand guidelines. They are not covered by the MIT License.
- **Channel3, Claude and PayPal APIs** are used under their providers' terms. Bring your own keys (see `.env.example`).

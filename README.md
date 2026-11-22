### hi, i'm noderguru 👋

i build production AI systems — agents, custom MCP servers, data pipelines and dashboards.
self-hosted, secured end to end, no vendor lock-in.

🌐 **[noderguru.dev](https://noderguru.dev)** · ✉️ **hello@noderguru.dev** · 🇺🇦 Ukraine · 🟢 open for freelance

---

#### 🛠️ what i build

| | |
|---|---|
| 🤖 **AI agents & MCP servers** | custom MCP servers with role-based access, agents that chat over business data, model choice by eval suites, per-user spend tracking |
| 🧠 **LLMs in production** | labeling and classification checked against a benchmark, code that verifies every number a model outputs, provider fallback (OpenRouter · Vertex · Bedrock), cost caps |
| 🕷️ **scraping & data collection** | past Cloudflare and anti-bot, Apify actors, Meta Graph & Ad Library, undocumented APIs watched by canaries |
| 🔌 **business integrations** | 1C over OData, Nova Poshta, Rozetka & Kasta seller APIs, Telegram bots, WireGuard into office networks |
| 📊 **data systems & dashboards** | Postgres views do the math, FastAPI, Next.js + shadcn/ui, Excel exports, mobile-first |
| 💹 **financial data** | macro & crypto from 25+ sources, 13F filings, live quotes, PnL and win rate |
| 🔐 **DevOps & security** | Docker Compose stacks, TOTP 2FA, read-only service accounts, secrets kept server-side, backups with restore checks, alerts |
| 💸 **agentic payments** | x402 (USDC / USDT), MPP — Tempo, EVM, Stripe, Lightning, Solana, Stellar; live in EconDash as a pay-per-call API for agents |
| 🔍 **SEO / AEO / GEO** | structured data at scale, answer- & generative-engine optimization, live on econdash.org |

#### 🚀 selected work

**📊 [EconDash](https://econdash.org)** · *my own product · since mar 2026* · [github.com/econdash](https://github.com/econdash)<br>
economic data for people and AI agents: 750+ indicators for 290+ countries from the World Bank, IMF, FRED,
Eurostat, OECD and WHO, every figure with its source and licence.
**390+ commits · 100+ merged PRs · 4 packages on PyPI**

- 🔌 **MCP server** — listed in the official MCP Registry as `org.econdash/econdash` and on Glama; works in ChatGPT, Claude, Grok, Cursor, VS Code
- 🧩 **one plugin, six platforms** — Claude Code, Claude apps, Grok Build, Gemini CLI, Cursor, Antigravity; ships with skills and eval prompts
- 🐍 **SDKs** — `econdash` Python client plus LangChain, LlamaIndex and CrewAI integrations
- 💸 **pay per call for agents** — HTTP 402 with x402 (USDC on Base) and MPP (USDC on Tempo and Solana), spend cap enforced by the client
- 🔍 **SEO / GEO / AEO** — Dataset and FAQPage structured data across chart pages, public uptime page

> client systems below — code is private, walkthrough on request

**🛍️ e-commerce operations platform** · *Ukrainian fashion brand · in production since aug 2026*<br>
started as a Rozetka rank tracker, grew into the brand's daily operating system.
**720+ commits · 1,600+ tests · 37 dashboard screens · 130+ SQL migrations**

- 🛒 **marketplaces** — daily organic rank and sales on Rozetka and Kasta (past Cloudflare), competitor and brand growth, evening repricing pushed to the Kasta hub, AI-drafted cards for new models
- 📸 **Instagram radar** — competitor shops, posts and prices, ad spend from the Meta Ad Library, demand gaps mined from comments (*"will there be shorts?"*)
- ⭐ **review audit** — 10+ sources (marketplaces, Google Maps, Facebook, Instagram, review sites) in one corpus, labeled by Claude Haiku against a hand-checked benchmark: 96% tone accuracy
- 🏢 **back office** — read-only 1C over OData + WireGuard (stock, barcodes, prices), Nova Poshta batch waybill printing with a canary for an undocumented API
- 🤖 **AI assistant** — chat over business data through its own MCP server, role-based access, model chosen by a ~100-case eval suite, per-user spend tracking
- 🔐 **platform** — Postgres · FastAPI · Next.js + shadcn/ui, TOTP 2FA, Telegram digests and alerts, nightly backups with restore checks

**🌍 macro & portfolio terminal** · *private investor · since oct 2026, in active development*<br>
macro, crypto and fund portfolios in one screen, with an AI that isn't allowed to make up numbers.
**130+ commits · 460+ tests · 25+ data sources**

- 📊 **macro & crypto** — daily snapshot from FRED, US Treasury, CFTC, CME, CBOE, CoinMetrics, DefiLlama, ETF flows and more; market regime summary
- ⚡ **divergences** — the database spots related assets drifting apart, an LLM explains why, one alert per event
- 💼 **portfolios** — Berkshire 13F decisions, a fund's live trades, your own ideas with live quotes (Binance, MOEX, TradingView), PnL and win rate
- 🧠 **AI with guardrails** — every number in a model answer is checked by code against the data; answers that fail never reach the screen; follow-up dialog under each answer

#### ⚙️ stack

[![stack](https://skillicons.dev/icons?i=nextjs,react,ts,tailwind,python,fastapi,postgres,docker,nginx,linux,githubactions&perline=11)](https://skillicons.dev)

![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6566F1?style=flat-square&logo=openrouter&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white)
![x402](https://img.shields.io/badge/x402-0052FF?style=flat-square&logoColor=white)

#### 🧭 path

⛓️ **2022** — blockchain nodes & validators → Linux, Docker, servers, Python scripting<br>
🧠 **2024** — fell into the AI rabbit hole, never left<br>
🏗️ **2026** — AI-first products end to end: my own data API for agents, client systems in production

---

📬 [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/viacheslav-orlov-econdash/)
[![X](https://img.shields.io/badge/@noderguru-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/noderguru)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com/users/_slavianchik_)
[![Email](https://img.shields.io/badge/hello@noderguru.dev-EA4335?style=flat-square&logo=maildotru&logoColor=white)](mailto:hello@noderguru.dev)

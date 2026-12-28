<a href="https://haircut-phi.vercel.app/"><img src="assets/hero.svg" width="100%" alt="Daniil Tkachev, software engineer for 5 years, focused on DeFi and on-chain analytics. A $1,000 position in the DOOM pool sells for an estimated $857." /></a>

# Hi, I'm Daniil

> **Software engineer · 5 years.** I started with automation that runs a real rental business, moved into fullstack B2B SaaS and AI agents, and now focus on **DeFi and on-chain analytics**.

I ship systems that stay maintainable, not demos that look good for a week.

<p>
  <img src="https://img.shields.io/badge/5%20years-0B0D0E?style=for-the-badge&logo=clockify&logoColor=white" alt="5 years" />
  <img src="https://img.shields.io/badge/DeFi%20analytics-9945FF?style=for-the-badge&logo=solana&logoColor=white" alt="DeFi analytics" />
  <img src="https://img.shields.io/badge/On--chain%20data-0F766E?style=for-the-badge&logo=duckdb&logoColor=white" alt="On-chain data" />
  <img src="https://img.shields.io/badge/AI%20agents-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="AI agents" />
  <img src="https://img.shields.io/badge/B2B%20SaaS-1D4ED8?style=for-the-badge&logo=stackblitz&logoColor=white" alt="B2B SaaS" />
  <img src="https://img.shields.io/badge/Founder-111827?style=for-the-badge&logo=rocket&logoColor=white" alt="Founder" />
</p>

<p>
  <a href="https://www.linkedin.com/in/daniil-tkachev-2b2970363"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPGNpcmNsZSBjeD0iNCIgY3k9IjQiIHI9IjIuNSIvPjxwYXRoIGQ9Ik0yIDloNHYxM0gyek05IDloNHYyYzEtMS42MDAgMi41MDAtMi4zMDAgNC4yMDAtMi4zMDAgMy42MDAgMCA0LjgwMCAyLjMwMCA0LjgwMCA2VjIyaC00di02LjUwMGMwLTEuODAwLS41LTMtMi4yMDAtM1MxMyAxMy43MDAgMTMgMTUuNTAwVjIySDl6Ii8%2BPC9zdmc%2B&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/Den4kD77967"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://builder-deck.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-4C1D95?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
</p>

---

### On-chain work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://haircut-phi.vercel.app/"><img src="assets/haircut.png" alt="Haircut: your $1,000 is not $1,000" /></a>
<h4><a href="https://github.com/cByteRun/haircut">Haircut</a> · What is a position really worth?</h4>
<p>A wallet shows the price. It does not show what the pool can pay. Haircut estimates sale proceeds from Solana pool reserves.</p>
<p><b>Result:</b> across 78 active pools, a $1,000 sale returns a median of $950. Across 93 dead pools the median is $1.</p>
<p><a href="https://haircut-phi.vercel.app/">Live demo</a> · <a href="https://github.com/cByteRun/haircut/blob/main/docs/ARCHITECTURE.md#sale-and-haircut">Method</a></p>
</td>
<td width="50%" valign="top">
<a href="https://token-pulse-blue.vercel.app/pulse"><img src="assets/pulse.png" alt="Token Pulse: market pulse dashboard" /></a>
<h4><a href="https://github.com/cByteRun/coingecko-long-tail-analytics">Token Pulse</a> · Do liquidity signals last?</h4>
<p>Tracks how Solana tokens change state across CoinGecko snapshots, then checks whether those changes held.</p>
<p><b>Result:</b> 1,457 of 2,131 changes (68.4%) held at the next snapshot. A forward test of 727 states found no support for either hypothesis, and I published that too.</p>
<p><a href="https://token-pulse-blue.vercel.app/pulse">Live demo</a> · <a href="https://www.youtube.com/watch?v=BzXn4aBBIVw">Video</a> · <a href="https://github.com/cByteRun/coingecko-long-tail-analytics/tree/main/validation">Validation</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://cbyterun.github.io/onchain-sql-research/"><img src="assets/sql.png" alt="SQL research: did pool reserves recover?" /></a>
<h4><a href="https://github.com/cByteRun/onchain-sql-research">On-chain SQL research</a> · Did reserves recover?</h4>
<p>I tracked 157 PumpSwap pools over 48 hours in DuckDB and checked the results independently in SQLite.</p>
<p><b>Result:</b> from 24h to 48h, the median reserve change rose 1.34 percentage points across available matches but fell 4.98 points for the same 27 pools.</p>
<p><a href="https://cbyterun.github.io/onchain-sql-research/"><img src="https://img.shields.io/badge/Compare_both_cohorts-08725C?style=for-the-badge" alt="Compare both cohorts" /></a></p>
<p><a href="https://cbyterun.github.io/onchain-sql-research/#query">View SQL</a> · <a href="https://github.com/cByteRun/onchain-sql-research/blob/main/observations.csv">CSV</a> · <a href="https://github.com/cByteRun/onchain-sql-research#reproduce-the-result">Reproduce</a></p>
</td>
<td width="50%" valign="top">
<a href="https://recorda-solana.vercel.app/"><img src="assets/recorda.png" alt="Recorda: bond servicing on Solana" /></a>
<h4><a href="https://github.com/cByteRun/recorda-solana">Recorda</a> · Who is owed a coupon?</h4>
<p>Bond servicing for tokenized assets on Solana Token-2022: record-date rights, coupon payments, voting and redemption.</p>
<p><b>Result:</b> a working MVP that keeps each holder's entitlement fixed after a transfer and flags payments without confirmation.</p>
<p><a href="https://recorda-solana.vercel.app/">Live demo</a> · <a href="https://github.com/cByteRun/recorda-solana/blob/main/docs/PRODUCT.md">Product case</a></p>
</td>
</tr>
</table>

**[BigQuery cross-check](https://cbyterun.github.io/onchain-sql-research/#bigquery)** · Of 125 pools missing from the final snapshot, 51 still appeared in PumpSwap instructions in the preceding 23 complete UTC hours. A missing snapshot alone cannot establish that liquidity disappeared. [Looker Studio report ↗](https://datastudio.google.com/reporting/8680ac7d-f9a7-4a8f-a09d-bea35f9829fa/page/PW7FG) · [Inspect the GoogleSQL](https://github.com/cByteRun/onchain-sql-research/blob/main/bigquery.sql).

---

### AI agents & business automation

<p>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Playwright" />
  <img src="https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white" alt="Selenium" />
  <img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  <img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" />
  <img src="https://img.shields.io/badge/Fault%20tolerance-991B1B?style=for-the-badge&logo=statuspage&logoColor=white" alt="Fault tolerance" />
  <img src="https://img.shields.io/badge/Alerting-EA580C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Alerting" />
</p>

| Case | Problem | What I built |
| --- | --- | --- |
| **StayOn** · rental business | Listings on OLX need constant paid promotion, tracked by hand in spreadsheets | Scheduled automation that checks promotion status before it pays. In the week of December 21–27, 2026 it handled **200 runs, 37 purchases and 6 renewals** |
| **[IdeaRoute](https://github.com/cByteRun/kinetria-ai)** · AI agent | Employee feedback gets lost between chats | A web and Telegram MVP. The agent groups recurring issues and cites the reports behind each answer. [Demo with synthetic data](https://kinetria-ai.vercel.app/login) |

- **Browser automation** with Playwright and Selenium across Chromium, Chrome and Firefox
- **Messengers** through Telegram bots (aiogram) and WhatsApp Web
- **24/7 operation** with schedulers, network retries and alerts sent to Telegram
- **Critical data** such as payment flows, secrets and validated Excel/CSV imports

---

### Engineering philosophy

<p>
  <img src="https://img.shields.io/badge/CPU--bound-DC2626?style=for-the-badge&logo=amd&logoColor=white" alt="CPU-bound" />
  <img src="https://img.shields.io/badge/I%2FO--bound-2563EB?style=for-the-badge&logo=datadog&logoColor=white" alt="I/O-bound" />
  <img src="https://img.shields.io/badge/Close%20to%20the%20metal-0F172A?style=for-the-badge&logo=cplusplus&logoColor=white" alt="Close to the metal" />
  <img src="https://img.shields.io/badge/Deadline%20aware-EA580C?style=for-the-badge&logo=clockify&logoColor=white" alt="Deadline aware" />
  <img src="https://img.shields.io/badge/Stack%20fits%20the%20goal-059669?style=for-the-badge&logo=stackblitz&logoColor=white" alt="Stack fits the goal" />
</p>

| Principle | How I decide |
| --- | --- |
| **CPU vs I/O** | Classify the workload first, then choose async I/O, workers, caching or compute isolation |
| **Close to the metal** | When the deadline allows, prefer the leaner, lower-level path |
| **Deadline balance** | If time is critical, ship a reliable MVP and refine it when the window opens |
| **Evidence first** | Publish the method, the limits and the negative results next to the number |

---

### Stack

<p>
  <img src="https://img.shields.io/badge/Data%20%26%20Web3-0F172A?style=flat-square" alt="Data & Web3" />
  <img src="https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Solana%20RPC-9945FF?style=flat-square&logo=solana&logoColor=white" alt="Solana RPC" />
  <img src="https://img.shields.io/badge/Token--2022-14F195?style=flat-square&logo=solana&logoColor=black" alt="Token-2022" />
  <img src="https://img.shields.io/badge/CoinGecko%20API-4BCC00?style=flat-square" alt="CoinGecko API" />
</p>

<p>
  <img src="https://img.shields.io/badge/Backend-0F172A?style=flat-square" alt="Backend" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" alt="Celery" />
</p>

<p>
  <img src="https://img.shields.io/badge/Product%20UI-0F172A?style=flat-square" alt="Product UI" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind" />
</p>

<p>
  <img src="https://img.shields.io/badge/Infra%20%26%20quality-0F172A?style=flat-square" alt="Infra & quality" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white" alt="Railway" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
  <img src="https://img.shields.io/badge/Ruff-261230?style=flat-square&logo=ruff&logoColor=D7FF64" alt="Ruff" />
</p>

---

### How I work

<p>
  <img src="https://img.shields.io/badge/Decision%20quality-1E3A8A?style=for-the-badge&logo=checkmarx&logoColor=white" alt="Decision quality" />
  <img src="https://img.shields.io/badge/TDD-111827?style=for-the-badge&logo=pytest&logoColor=white" alt="TDD" />
  <img src="https://img.shields.io/badge/Docs%20as%20interface-0F766E?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Docs as interface" />
  <img src="https://img.shields.io/badge/Linear-5E6AD2?style=for-the-badge&logo=linear&logoColor=white" alt="Linear" />
  <img src="https://img.shields.io/badge/North%20Star-F59E0B?style=for-the-badge&logo=starship&logoColor=black" alt="North Star" />
</p>

- **Decision quality first.** I compare alternatives and choose from the task, not from habit.
- **TDD by default.** Behavior is specified before complexity grows.
- **Documentation as interface.** OpenAPI and runbooks let the product run without me in the room.
- **Founder-grade ownership.** Product, API, workers and deploys are one system.

---

### Open for

- **Remote roles** in on-chain, DeFi and data analytics
- **Contracts** for DeFi dashboards, DEX data pipelines, AI agents and business automation

<p>
  <a href="https://www.linkedin.com/in/daniil-tkachev-2b2970363"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPGNpcmNsZSBjeD0iNCIgY3k9IjQiIHI9IjIuNSIvPjxwYXRoIGQ9Ik0yIDloNHYxM0gyek05IDloNHYyYzEtMS42MDAgMi41MDAtMi4zMDAgNC4yMDAtMi4zMDAgMy42MDAgMCA0LjgwMCAyLjMwMCA0LjgwMCA2VjIyaC00di02LjUwMGMwLTEuODAwLS41LTMtMi4yMDAtM1MxMyAxMy43MDAgMTMgMTUuNTAwVjIySDl6Ii8%2BPC9zdmc%2B&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/Den4kD77967"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://builder-deck.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-4C1D95?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
</p>

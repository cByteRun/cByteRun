# Daniil Tkachev · On-Chain Analytics Engineer

I study liquidity on Solana and build tools that turn pool data into decisions. My starting question is simple: **if a wallet shows $1,000, how much could the holder actually sell for?**

[Try Haircut](https://haircut-phi.vercel.app/) · [Explore Token Pulse](https://token-pulse-blue.vercel.app/pulse) · [LinkedIn](https://www.linkedin.com/in/daniil-tkachev-2b2970363) · [Portfolio](https://builder-deck.vercel.app/)

## Solana liquidity research

### [Haircut](https://github.com/cByteRun/haircut) · Estimating exit value

For the DOOM pool shown below, the model estimated **$857 back on a $1,000 sale**, down from $902 six hours earlier. At a $5,000 sale size the estimate fell to $2,731, or about 55% of the quoted value. These are single-pool estimates before fees.

[![Haircut case study showing how a hypothetical sale affects proceeds](https://raw.githubusercontent.com/cByteRun/haircut/main/docs/screenshots/case-card.png)](https://haircut-phi.vercel.app/)

[Read the methodology](https://github.com/cByteRun/haircut/blob/main/docs/ARCHITECTURE.md#sale-and-haircut) · [Inspect the code](https://github.com/cByteRun/haircut)

### [Token Pulse](https://github.com/cByteRun/coingecko-long-tail-analytics) · Testing liquidity signals

I tracked changes in Solana pool activity across CoinGecko snapshots. **1,457 of 2,131** state changes persisted to the next snapshot. Persistence alone says little about future performance. A separate forward test of 727 observations supported neither hypothesis at 24 or 48 hours.

[Review the validation files](https://github.com/cByteRun/coingecko-long-tail-analytics/tree/main/validation) · [Watch the walkthrough](https://www.youtube.com/watch?v=BzXn4aBBIVw)

### [Solana SQL research](https://github.com/cByteRun/onchain-sql-research) · How missing pools change a result

Only **32 of 157** PumpSwap pools reappeared in the 48-hour snapshot. From 24 to 48 hours the median reserve change improved by 1.34 percentage points across available matches. For the same 27 pools present throughout, it fell by 4.98 points. The dashboard lets you switch between the samples.

[Compare both cohorts](https://cbyterun.github.io/onchain-sql-research/) · [Read the SQL](https://github.com/cByteRun/onchain-sql-research/blob/main/cohort.sql)

## Engineering work

| Project | What I built |
| --- | --- |
| [Recorda](https://github.com/cByteRun/recorda-solana) · Solana | A tokenized bond servicing MVP that separates payment entitlement from execution and flags missing confirmations for review. |
| [IdeaRoute](https://github.com/cByteRun/kinetria-ai) · Applied AI | A web and Telegram MVP for employee feedback. A manager can trace an AI summary back to individual reports. [Try the demo with synthetic data](https://kinetria-ai.vercel.app/login). |
| StayOn · Rental operations | Five years of automation for rental listings. The system checks promotion status before payment, replacing daily spreadsheet updates with occasional reviews. On December 21–27, 2026 it handled 200 scheduled runs, including 37 purchases and 6 renewals. |

**Tools** · SQL, Python, TypeScript, PostgreSQL, Next.js, FastAPI, Docker, Solana RPC and CoinGecko API.

## Work with me

Open to remote on-chain analytics roles and contracts for DeFi dashboards, data pipelines and business automation.

[Contact me on LinkedIn](https://www.linkedin.com/in/daniil-tkachev-2b2970363) · [X](https://x.com/Den4kD77967) · [More work](https://builder-deck.vercel.app/)

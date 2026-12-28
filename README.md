# Daniil Tkachev · On-Chain Analytics Engineer

I study liquidity on Solana and build tools that turn pool data into decisions. My starting question is simple: **if a wallet shows $1,000, how much could the holder actually sell for?**

[Try Haircut](https://haircut-phi.vercel.app/) · [Explore Token Pulse](https://token-pulse-blue.vercel.app/pulse) · [LinkedIn](https://www.linkedin.com/in/daniil-tkachev-2b2970363) · [Portfolio](https://builder-deck.vercel.app/)

## Solana liquidity research

### [Haircut](https://github.com/cByteRun/haircut-solana) · Estimating exit value

In one BALL pool snapshot, a position marked at **$1,000** returned an estimated **$627 before fees** in the sale model. Change the position size to see how pool depth affects the estimate. The model uses reported reserves and cannot guarantee an execution price.

[![Haircut case study showing how a hypothetical sale affects proceeds](https://raw.githubusercontent.com/cByteRun/haircut-solana/main/docs/screenshots/case-card.png)](https://haircut-phi.vercel.app/)

[Read the methodology](https://github.com/cByteRun/haircut-solana/blob/main/docs/ARCHITECTURE.md#sale-and-haircut) · [Inspect the code](https://github.com/cByteRun/haircut-solana)

### [Token Pulse](https://github.com/cByteRun/coingecko-long-tail-analytics) · Testing liquidity signals

I tracked changes in Solana pool activity across CoinGecko snapshots. **1,457 of 2,131** state changes persisted to the next snapshot. Persistence alone says little about future performance. A separate forward test of 727 observations supported neither hypothesis at 24 or 48 hours.

[Review the validation files](https://github.com/cByteRun/coingecko-long-tail-analytics/tree/main/validation) · [Watch the walkthrough](https://www.youtube.com/watch?v=BzXn4aBBIVw)

## Engineering work

| Project | What I built |
| --- | --- |
| [Recorda](https://github.com/cByteRun/recorda-solana) · Solana | A tokenized bond servicing MVP that separates payment entitlement from execution and flags missing confirmations for review. |
| [IdeaRoute](https://github.com/cByteRun/kinetria-ai) · Applied AI | A web and Telegram MVP for employee feedback. A manager can trace an AI summary back to individual reports. [Try the demo with synthetic data](https://kinetria-ai.vercel.app/login). |
| StayOn · Rental operations | Five years of automation for rental listings. The system checks promotion status before payment, replacing daily spreadsheet updates with occasional reviews. In one week it handled 200 scheduled runs, including 37 purchases and 6 renewals. |

**Tools** · SQL, Python, TypeScript, PostgreSQL, Next.js, FastAPI, Docker, Solana RPC and CoinGecko API.

## Work with me

Open to remote on-chain analytics roles and contracts for DeFi dashboards, data pipelines and business automation.

[Contact me on LinkedIn](https://www.linkedin.com/in/daniil-tkachev-2b2970363) · [X](https://x.com/Den4kD77967) · [More work](https://builder-deck.vercel.app/)

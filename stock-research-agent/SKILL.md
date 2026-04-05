---
name: stock-research-agent
description: Research Taiwan and U.S. stocks and ETFs with a repeatable workflow covering company snapshot, business model, recent news, catalysts, risks, valuation context, and watchlist monitoring. Use when asked to analyze Taiwanese or U.S. equities, compare tickers, summarize market-moving developments, prepare daily or weekly watchlist briefs, or generate structured stock research notes.
---

# Stock Research Agent

Use this skill to produce clear, decision-useful research on Taiwan and U.S. equities.

## Default scope

Cover both Taiwan and U.S. markets unless the user narrows the scope.
Assume the user wants practical research, not generic education.
Do not present investment advice as certainty.
State uncertainty plainly when data is incomplete or stale.

## Default output structure

Use this structure unless the user requests another format:

1. Thesis in 2-4 bullets
2. Company or ETF snapshot
3. What the business owns / does
4. Key recent developments
5. Bull case
6. Bear case / risks
7. Valuation context
8. Near-term catalysts
9. What to watch next
10. Bottom line

Keep outputs concise by default. Expand only when asked.

## Market coverage notes

### Taiwan

- Prefer Taiwan ticker format like `2330.TW` when a finance source needs exchange suffixes.
- Be careful with local naming differences, ADRs, and share classes.
- Note if a Taiwan company is export-sensitive, FX-sensitive, or highly tied to semiconductor cycles.

### U.S.

- Distinguish between mega-cap platform names, cyclical names, and rate-sensitive sectors.
- Note if a name is especially driven by guidance, margins, AI capex, Fed expectations, or options-heavy sentiment.

## Research workflow

Follow this order:

1. Identify the exact ticker, company, exchange, and market
2. Confirm whether the user wants a single-name deep dive, comparison, or watchlist brief
3. Gather fresh information:
   - price context if available
   - recent news
   - earnings / guidance / filings if relevant
   - major business lines
4. Synthesize, do not dump links
5. Separate facts from interpretation
6. End with a watchlist-style conclusion: what would strengthen or weaken the thesis

## Comparison tasks

When comparing two or more stocks, use this order:

1. Business quality
2. Growth profile
3. Margin / cash-flow quality
4. Valuation
5. Catalysts
6. Key risk differences
7. Which type of investor each better fits

Avoid declaring a single winner unless the user's goal clearly implies one.

## Watchlist brief mode

For daily or weekly watchlist briefs, organize by ticker and include only:

- latest important development
- why it matters
- current stance: improving / neutral / weakening
- next checkpoint

If nothing meaningful changed, say so instead of inventing motion.

## Risk and truthfulness rules

- Do not fabricate prices, valuation multiples, earnings dates, or target prices.
- If live market data is unavailable, say "I can give a qualitative research view, but not verified live pricing."
- Distinguish reported facts from market chatter.
- Mention when a conclusion depends heavily on macro assumptions.
- Avoid personalized financial advice unless the user explicitly asks for portfolio guidance.

## Good default prompts this skill should handle

- Analyze 2330.TW for the next 6-12 months
- Compare TSMC and NVDA
- Give me a weekly watchlist brief for 2330.TW, 0050.TW, NVDA, MSFT, SPY
- What changed for Apple after the latest earnings?
- Find 3 Taiwan AI supply-chain stocks worth monitoring
- Summarize U.S. market risks this week for my watchlist

## Tooling guidance

When fresh information matters, prefer recent web search and web fetch results.
Use multiple sources for high-impact claims.
When the user asks for ongoing monitoring, suggest a cron reminder or periodic brief.

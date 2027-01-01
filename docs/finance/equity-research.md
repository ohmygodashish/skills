# Equity Research

## What it does

`equity-research` combines two stock research modes in one skill. **Screening mode** deploys parallel research agents to autonomously discover, screen, score, and rank stocks across small/mid/large-cap tiers based on vague natural-language inputs or structured parameters. It supports India (NSE/BSE), US (NYSE/NASDAQ), Hong Kong (HKEX), and A-Shares (SH/SZ) across all sectors and the Growth, Value, Dividend, Momentum, Quality, and Turnaround styles, returning a ranked shortlist of up to 10 stocks with per-stock scorecards (thesis, financials, moat rating, red flags) written to `RESEARCH/SCREENER_[Market]_[Style]_[CapTier]_Shortlist.md`. It refuses penny stocks, OTC/pink sheets, leveraged/inverse ETFs, explicit price predictions, and unsupported markets. **Deep-Dive mode** conducts 8-phase fundamental investment due diligence with parallel multi-agent research, producing a cited report covering Business Foundation, Industry Analysis, Business Breakdown, Financial Quality, Governance Analysis, Market Sentiment, Valuation & Moat, and Final Synthesis, with a 0-10.0 Final Score, text band, and action label written to `RESEARCH/STOCK_[ticker]_[company]_Research_Report.md`.

## When to reach for it

You invoke this by typing `/equity-research`.

The ideal flow is to **screen first** to find and rank candidates, then **deep-dive** the chosen ticker. A request that clearly maps to one mode goes straight to that mode with no mode menu: "screen this sector", "find high-growth small caps in India", or "shortlist momentum stocks in the US" runs Screening; "deep dive on TCS", "research this ticker fundamentally", or "8-phase due diligence on X" runs Deep-Dive. A bare `/equity-research` or an open-ended request that does not specify screening versus deep-dive lists both modes in that order and asks whether to run the full flow (recommended) or only selected modes, then waits for the answer. The full flow runs Screening first and offers Deep-Dive on a chosen candidate through the shortlist's post-report handoff prompt; Deep-Dive never starts without explicit user consent and a chosen ticker. Screening-only stops after the shortlist and handoff offer. Deep-Dive-only starts input collection directly and does not require screening first.

| Your situation | What `equity-research` gives back |
| --- | --- |
| Vague search prompt like 'high growth small caps in NSE' | Screening mode: autonomous multi-agent screening and ranking across NSE/BSE, NYSE/NASDAQ, HKEX, and SH/SZ |
| Filtering quality stocks from market noise | Screening mode: top 10 ranked shortlist with per-stock scorecards (thesis, moat, red flags) ready for due diligence |
| Going from an idea to full due diligence | Full flow: ranked shortlist first, then an offered Deep-Dive on the chosen ticker with market, style, and holding period carried forward |
| Performing fundamental due diligence on a specific stock | Deep-Dive mode: 8-phase comprehensive investment report (Financial Quality, Moat, Governance, Sentiment, Valuation) with a weighted Final Score |
| Multi-agent parallel market research | Deep-Dive mode: parallel agent research execution with cited source verification and bear/bull case synthesis |

## Interactive output

The markdown output under `RESEARCH/` is always the primary output and is always written first. An interactive HTML sibling is optional, never a replacement, and is built only when the user asks for it or accepts the offer.

- **Screening:** offered once in the post-report handoff prompt (or on direct request). The self-contained HTML sibling next to the shortlist carries the header with market, style, cap tier, and screening date; a ranked table sortable by score, rank, and cap tier and filterable by moat rating; each row expandable to its full scorecard; red flags visible without expanding the row; and the disclaimer and A-E source quality legend verbatim.
- **Deep-Dive:** offered once after the saved report path is confirmed. The self-contained HTML sibling next to the report carries a sticky table of contents across the 8 phases with the Final Score and Action Label in the header; collapsible phase sections (Final Synthesis expanded by default); the Final Score as its 4-dimension weighted breakdown (Business 20%, Financial 25%, Governance 15%, Valuation & Moat 40%) with its band; a prominent Risk Assessment and source-integrity section; and all sources as a linked list with their A-E quality ratings.

Both modes write one self-contained HTML file with inline CSS and JavaScript, no external dependencies, no build step, and no CDN links, so it works offline from a `file://` URL. The page is readable at phone width and on desktop, respects `prefers-color-scheme`, and carries the same content as the markdown file. `RESEARCH/` is added to `.gitignore` (in git repositories) so research output is not committed.

## Underlying Specification

The full prompt specification and agent execution rules for this skill are maintained at [`skills/finance/equity-research/SKILL.md`](../../skills/finance/equity-research/SKILL.md). The mode workflows, shared standards, and supporting references live under `skills/finance/equity-research/references/`.

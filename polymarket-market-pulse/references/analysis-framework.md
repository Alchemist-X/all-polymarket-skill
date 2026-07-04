# Analysis Framework

## Module Overview

The analysis process has four interconnected modules:

```
A1 (Information Sourcing) → A2 (Reasoning & Prediction)
                                    ↓
B1 (Market Assessment)    → C1 (Comments Validation) → B2 (Trade Idea & Execution)
```

## A1: Information Sourcing

### Source Priority (highest to lowest reliability)

1. **Official data** - Government statistics, corporate filings, official announcements
2. **Authoritative media** - Reuters, AP, Bloomberg, BBC, established newspapers
3. **Domain experts** - Named analysts, researchers with verifiable track records
4. **Prediction aggregators** - Metaculus, PredictIt, other forecasting platforms
5. **Social/opinion** - Twitter/X, Reddit, forums (use only as sentiment signal)

### Source Evaluation Checklist

- Is the source primary (direct observation) or secondary (reporting on others)?
- Does the source have incentive to bias the information?
- When was the information published? **Record the publication date next to every source**; for events resolving within weeks, prefer sources from the last 30 days.
- Can the claim be corroborated by an independent source?
- **Independence check**: does this source trace to the same underlying story, wire report, or announcement as a source you already counted? Same-origin echoes are ONE piece of evidence, not several — five outlets re-reporting one press release is one fact.

### Search Strategy

For each market question, construct 3-5 targeted web searches:
1. Direct factual query about the event/outcome
2. Expert analysis or forecast for the topic
3. Recent news or developments that could shift probability
4. **Disconfirmation search (required)**: one search framed to FALSIFY your current lean — if you lean No, search for the strongest reasons Yes happens, and vice versa
5. The resolution/settlement data source itself where one exists (CME settlement page, official statistics release, league table)

Record every source URL, its publication date, and the key data point from each.

**Evidence-starvation rule**: if the searches return only navigational pages (schedules, odds-aggregator index pages, topic hubs) with no dated, quotable facts, say so explicitly. An evidence-starved market can still get a probability estimate from base rates, but it must NOT carry a tradeable edge claim — mark it "insufficient evidence, no trade" instead of manufacturing conviction.

## A2: Reasoning & Prediction

### Semi-Structured Probability Estimation

Probability estimation uses an "evidence-based structured adjustment" method: establish a baseline first, then explicitly record the direction, strength, and adjustment magnitude for each piece of evidence, forming an auditable reasoning chain.

#### Step 1: Establish Base Probability

| Situation | Base Source |
|-----------|------------|
| Historical frequency data available | Use historical frequency (e.g., "similar events occurred 12% of the time over the past 10 years") |
| No historical data but authoritative forecasts exist | Use the median of authoritative forecasts |
| Neither available | Use current market price as starting point (but mark "market price as prior") |

For longshot markets (Yes < 20%): **mandatory use of historical base rate** — do not use market price as prior.

#### Step 2: Evidence Registry

For each piece of evidence collected, fill in the following table (this table must be displayed in the report):

| # | Evidence Summary | Source | Date | Direction | Strength | Adjustment | Updated Prob |
|---|------------------|--------|------|-----------|----------|------------|--------------|
| 0 | Base probability | {source} | — | — | — | — | {base}% |
| 1 | {evidence_1} | {URL} | {YYYY-MM-DD} | ↑/↓ | Strong/Med/Weak | ±X% | {new}% |
| 2 | {evidence_2} | {URL} | {YYYY-MM-DD} | ↑/↓ | Strong/Med/Weak | ±X% | {new}% |
| ... | ... | ... | ... | ... | ... | ... | ... |
| N | **Final estimate** | — | — | — | — | — | **{final}%** |

#### Strength-to-Adjustment Mapping

These ranges are **defaults for one INDEPENDENT piece of evidence**, not a quota to spend:

| Strength | Adjustment Range | Typical Sources |
|----------|------------------|-----------------|
| Strong | ±10-20% | Official data, established facts, authoritative forecasts |
| Medium | ±5-10% | Mainstream media reports, expert analysis, statistical models |
| Weak | ±1-5% | Social sentiment, single sources, indirect evidence |

**Independence discipline (mandatory):**
- Sources that trace to the same underlying story or announcement share ONE registry row (list the extra URLs in that row) — they never stack as separate adjustments.
- Market structure is not evidence about the event: liquidity, volume, or "the market is deep" must never appear as a registry row that moves the probability.
- Single-fact saturation cap: everything downstream of ONE underlying fact may move the estimate by at most the Strong range (±20%) in total, no matter how many outlets repeat it.

#### Step 3: Assign Confidence

- **High**: Multiple strong pieces of evidence point in the same direction, no contradictory signals in the evidence registry
- **Medium**: Moderate evidence supports the estimate, but 1-2 contradictory pieces or information gaps exist
- **Low**: Conflicting signals, limited information, or heavy reliance on assumptions

#### Step 4: Cross-Checks

After completing the estimate, perform three checks:
1. **Anchoring check (hard gate)**: The market price is the aggregated belief of informed money. A gap > 25pp between your estimate and the market is an extraordinary claim — it requires (a) naming the specific mechanism by which the market is wrong (stale information, structural flow bias, misread resolution rule), AND (b) at least 2 independent, dated, verified sources supporting your side. If either is missing, cap the claimed edge at the "weak" tier or mark the market not tradeable this round. Never let a large computed edge survive on base rates alone.
2. **Reversal check**: If you flip the direction, could the same evidence support the opposite conclusion? If yes, lower the confidence level.
3. **Evidence gate**: If the registry contains zero verified external evidence rows (only the base rate), the market must NOT carry a tradeable edge claim — write "insufficient evidence, no trade" regardless of how large the computed gap is.

### Common Reasoning Pitfalls to Avoid

- **Anchoring**: Don't over-weight the current market price as truth
- **Recency bias**: Don't over-weight the latest headline
- **Narrative fallacy**: Don't construct compelling stories from sparse data
- **Base rate neglect**: Always start from historical frequency when available

### Tail Mispricing (Longshot & Favorite Bias)

#### The Phenomenon
In prediction markets, low-probability events (Yes < 20%) TEND to be overpriced, and deep favorites (> 80%) correspondingly underpriced. Causes:
- Retail traders are drawn to high payoff ratios (5:1, 10:1) for psychological excitement
- Narrative-driven: dramatic events (regime change, war outbreak) naturally attract attention and capital
- Psychological resistance to shorting (buying No) — the illusion of "win small, lose big"

#### A Prior, NOT a Formula
The bias is real on average but its size varies wildly by market type, liquidity, and how many professionals trade it. **Never apply a mechanical haircut to the market price.** The correct use:
1. A cheap tail is a HYPOTHESIS that the Yes side is overpriced — it earns you a closer look, not an automatic No.
2. Confirm or reject the hypothesis with event-specific work: a named historical base rate for the reference class, plus at least one dated, verified source about THIS event. If the base rate and the evidence do not clearly sit below the market price, there is no No-side edge — move on.
3. Be MOST suspicious of the haircut on deep, tight-spread markets: those are exactly where professional flow has already arbitraged the bias away.
4. The bias cuts both ways: scan deep favorites (Yes > 80%) for underpricing with the same discipline — a favorite the evidence says is being underestimated is a Buy Yes candidate.

#### The Economics of Buying No (Read Before Recommending)
A high win rate is NOT positive expected value. Buying No at 88¢ that is truly worth 90¢ earns 2¢ upside against 88¢ downside — the occasional loss erases dozens of wins, and fees plus spread eat most of the 2¢. A No recommendation must state: the No-side edge AFTER fees and spread, the loss-case scenario, and why the market's Yes buyers are wrong about THIS event.

#### Direction Balance Self-Check (mandatory)
Before finalizing recommendations, count your directions across the candidate pool. If every recommendation is Buy No (or every one is Buy Yes), treat that as a red flag that you are mechanically applying a bias prior instead of weighing event evidence — re-examine each recommendation's event-specific case before submitting.

## B1: Market Assessment

### Edge Calculation

```
Edge = AI_estimated_probability - Market_implied_probability
```

- `Market_implied_probability` = outcome price from Polymarket (e.g., 0.35 = 35%)
- Positive edge on "Yes" → buy Yes tokens
- Negative edge on "Yes" (positive edge on "No") → buy No tokens

### Edge Thresholds

| Edge (absolute) | Signal Strength | Action |
|------------------|-----------------|--------|
| > 20% | Strong | High-priority recommendation |
| 10-20% | Moderate | Standard recommendation |
| 5-10% | Weak | Mention but note low confidence |
| < 5% | Noise | Skip, insufficient edge |

Edge must be quoted NET of costs: subtract the spread you would cross and expected fees before comparing against these tiers. A gross 6% edge on a wide-spread tail is usually a net zero. Remember an edge > 25pp is an extraordinary claim — it must pass the anchoring hard gate in A2 Step 4 before it can be recommended.

### Four-Dimensional Market Scoring

Rate each market 1-5 on:

1. **Information Flow**: How much information asymmetry exists? Can web-accessible data give an edge over the crowd?
2. **Resolution Clarity**: How clearly defined are the resolution criteria? Is there ambiguity risk?
3. **Liquidity**: How deep is the order book? Can positions be entered and exited without excessive slippage?
4. **Volatility**: How much has the price moved recently? High volatility = more opportunity but also more risk.

## C1: Comments Validation

### Purpose

Serves as an independent verification layer for probability estimates. Web search (A1) provides macro-level information, while comments provide micro-level perspectives from actual position holders — they often possess more specialized domain knowledge and better understand the nuances of resolution rules.

### Comment Signal Classification

| Signal | Weight | Notes |
|--------|--------|-------|
| Cites verifiable news sources | High | Can directly update probability after click-through verification |
| Quantitative models/data | Medium-High | Verify logic is sound before incorporating |
| Resolution rule discussions | Medium | Reveals resolution ambiguity risks |
| Sentiment/narrative | Low | Use only as sentiment signal, does not change probability |
| Claims of insider information | Low | Ignore unless corroborated by other sources |

### Adjustment Magnitude

- Substantive overlooked evidence discovered: ±5-15%
- Resolution rule ambiguity discovered: downgrade confidence from High to Medium, or Medium to Low
- No new information found: no adjustment (this is the most common outcome)

### Caveats

- Comments contain noise and bias — position holders naturally tend to argue in favor of their own direction
- Do not raise probability simply because "most comments are bullish"
- Focus on **argument quality** rather than **quantity or direction**

## B2: Trade Idea & Execution

### Position Sizing: Quarter-Kelly Criterion

Full Kelly:
  f* = (p - c) / (1 - c)

Quarter Kelly (recommended):
  f_q = f* / 4
  position = min(f_q × bankroll, 0.10 × order_book_depth_at_2%_slippage)

Reference bankroll: $10,000 (adjust to user's stated bankroll if provided).

Edge cases:
- f* ≤ 0: no edge — do not bet
- f* > 1.0: cap display at 100%, still apply quarter Kelly
- Liquidity cap < $50: warn very thin liquidity

### Monthly Return Estimation

  expected_return = (p - c) / c
  monthly_return = (1 + expected_return) ^ (30 / d) - 1

Duration handling:
- d < 7 days: floor at 7, flag "illustrative only"
- d > 365 days: compute normally, note long capital lock-up
- No end_date: default 90 days, mark "(assumed)"

### Order Placement Strategy

- **Limit orders preferred**: Place limit orders at or slightly better than current market
- **Avoid market orders**: Slippage on thin books can be significant
- For "Yes" bets: place limit buy at or just above best bid
- For "No" bets: place limit buy on No token at or just above best bid

### Risk Disclosure

Always note:
- Prediction markets carry risk of total loss
- Resolution criteria may be interpreted unexpectedly
- Liquidity can disappear, making exit difficult
- Past market accuracy does not guarantee future accuracy

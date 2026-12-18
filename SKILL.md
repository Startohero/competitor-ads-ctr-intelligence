---
name: competitor-ads-ctr-intelligence
version: 0.1.0
tier: pro-level-2
description: Analyze the Top 10 competitors' new winning and timeless products using CTR/ads signals, estimated GMV, GPM, and real purchase comments to rank which products are worth buying samples to test first.
---

# Competitor Ads CTR Intelligence — Pro Level 2

> Want to know which products are worth buying samples to test — before spending money on stock and trial ads?

This skill reduces the number of samples you need to buy and avoids blind testing. It does not replace quality checks, legal checks, landed-cost calculations, return-rate checks, or real product experience.

## Activate when
- The user wants to build an assortment from the Top 10 competitors in the category.
- New winning products need to be separated from timeless products.
- Candidates worth sampling/testing first need ranking by ads and sales signals.
- The user provides their own Kalodata or FastMoss export/API/account, or accepts research using public sources.

## Do not activate when
- Only broad idea-finding is needed: use Product Scout.
- A product is already chosen and landed cost/legal/P&L is needed: hand off to Sourcing CFO.
- The user asks for a competitor's absolute CTR but the source has no clicks/impressions: explain the limit and use a labeled proxy.

## Required inputs
| Input | If missing |
|---|---|
| Category, market, sales channel, price range | Ask, or state assumptions explicitly |
| Candidate competitor list | Build the list yourself and state the Top 10 selection criteria |
| Time window | By default, split 7/30 days for new winners and 90/180 days for timeless, if the data exists |
| Paid data source | Use public sources and lower confidence; never fabricate Kalodata/FastMoss figures |

## Workflow

### 1. Select the Top 10 competitors
Do not select by follower count alone. Score category/segment relevance, the latest GMV or sales signals, ads/video activity, channel coverage, and price/positioning comparability. Record why each competitor was selected and which were excluded.

### 2. Map each competitor's products
Collect products, prices, appearance date/listing age if available, related videos/ads, selling creators/shops, estimated GMV/sales, views, and growth signals. Every figure carries its source, market, time window, and a MEASURED/ESTIMATED/UNVERIFIED label.

### 3. Classify new winners and timeless products
- **New winner:** strong growth or emergence within 7/30 days, many new creatives/creators, but durability not yet proven.
- **Timeless:** steady sales over 90/180 days, many shops/creators, repeat demand, not dependent on a short trend/season.
- **Short trend/seasonal:** fast growth tied to an event, a season, or a single creative.
- **Insufficient data:** do not force a classification.

### 4. Read CTR and ads signals within source limits
- TikTok Creative Center: record the CTR percentile, budget level, reach/likes, and creative longevity; never convert a percentile into an absolute CTR percentage.
- Meta Ad Library: never claim CTR/spend/ROAS. Use proxies: runtime, number of variants, impressions ranking if the interface provides it, and purchase-intent comments.
- Kalodata/FastMoss: use estimated GMV/sales, GPM, video/ad performance, and the effectiveness fields actually present in the export. Never call an estimated field CTR unless the source defines it that way.
- The user's own ads account: absolute CTR equals clicks divided by impressions; state clearly whether it is link CTR or all CTR.

### 5. Verify purchase intent
Where the data allows, read a minimum of 50 comments for candidates entering the deep round. Classify them as asking price/how to buy, already purchased, price/quality objections, seeding/suspected seeding, and irrelevant. State the true sample size read; if under 50, say so clearly and lower confidence.

### 6. Score Demand Signal Score and build the assortment
Score using the reference `references/scoring-and-data-sources.md`. Keep the demand score separate from the risk score. Propose an assortment by role:
- A timeless core to hold baseline revenue.
- New winners for controlled testing.
- Small experiments only when sample/ads costs are low and stop criteria are clear.

### 7. Sample/test gate
Only recommend buying samples when a candidate has strong enough demand evidence, ads/sales signals, and purchase comments. Hand candidates that pass the gate to Sourcing CFO to check supply, legal, landed cost, and P&L before any GO decision.

## Required output
- A Top 10 competitor table with selection reasons.
- A table of new winner/timeless/short-trend/insufficient-data products.
- An ads-signal table: source, CTR percentile or proxy, estimated GMV/sales, GPM, creative longevity, and data labels.
- A comment audit: sample size, purchase-intent rate, seeding signs, and main objections.
- Demand Signal Score, risk, confidence, and the sample/test-worthiness ranking.
- A proposed assortment by role and the next verification step.

## Stop / handoff
- Stop and request data when the market/category cannot be determined or sources materially conflict.
- Hand off to Sourcing CFO when a candidate passes the sample/test gate.
- Never buy samples, run ads, contact suppliers, or commit costs without approval.

## Critical errors
- Fabricating absolute CTR, GMV, sales, or sources.
- Converting a TikTok CTR percentile into a CTR percentage.
- Claiming Facebook CTR from Meta Ad Library.
- Treating estimated Kalodata/FastMoss figures as true backend numbers.
- Claiming that sampling/quality/legal checks can be skipped entirely.
- Using shared accounts/credentials the user has no rights to, or putting credentials into the repository/output.
- Copying a competitor's creative, content, or identity instead of extracting principles and creating differentiation.

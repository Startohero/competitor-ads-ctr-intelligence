# Scoring and Data Sources — Competitor Ads CTR Intelligence

## Demand Signal Score: 100 points

| Group | Points | Evidence |
|---|---:|---|
| Recent sales/GMV velocity | 25 | 7/30/90-day sales/GMV, growth, number of shops/creators selling |
| Content/ads effectiveness | 20 | GPM, TikTok CTR percentile, Meta proxies, creative longevity, number of variants |
| Purchase intent in comments | 15 | Audit of at least 50 comments where possible, seeding separated out |
| Timeless durability | 15 | Steady sales over 90/180 days, repeat demand, no season/trend dependence |
| Competitive gap | 15 | Unsolved pain points, positioning/price whitespace |
| Cheap-to-test | 10 | Easy-to-buy sample, easy-to-produce creative, clear stop criteria |

The score is a ranking tool, not a probability of success. If critical data is missing, mark it `PROVISIONAL SCORE` and cap confidence.

## Metrics

- `Absolute CTR = clicks / impressions × 100%`. Only use it when both real clicks and real impressions exist.
- `GPM = GMV / views × 1,000`. If GMV/views are estimated, GPM is estimated too.
- `Comment purchase intent = valid asking-to-buy/purchased comments / total classified comments`. Always state the sample size.
- `Creative longevity`: the number of days a creative, or variants of the same idea, remain active, where the source can prove it.

## Source matrix

| Source | Can be used for | Must not be claimed |
|---|---|---|
| TikTok Creative Center Top Ads | CTR percentile, budget level, reach/likes, creatives permitted for display | Absolute CTR, sales, a competitor's full ads |
| Meta Ad Library | Running creatives, runtime, variants, impressions proxy if available | CTR, spend, ROAS, commercial advertising sales |
| Kalodata | Estimated GMV/sales, shop/product/creator/video/live, ads fields present in the account/export | True backend numbers; CTR if the data field does not define it |
| FastMoss | Estimated GMV/sales, product/creator/video/ads, GPM and effectiveness fields present in the export | True backend numbers; absolute CTR without clicks/impressions |
| The user's own ads account | The user's own real CTR/CPC/CVR/ROAS | A competitor's real performance |

## Assortment classification

The following mix is a starting point for discussion, not a universal rule:

- 50–60% timeless core.
- 25–35% new winners to test.
- 10–15% small experiments.

Adjust for budget, seasonality, category life cycle, and creative production capacity. Every candidate must still pass through Sourcing CFO before GO.

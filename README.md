# Vanton Neckwear Keyword Repository

This repository is the working keyword evidence base for **Vanton Neckwear** Etsy listings.

## Purpose

Build Etsy titles and 13 tags from real product truth + market evidence + observed buyer search behavior, instead of choosing keywords from search volume alone.

## Evidence Layers

1. **MARKET DATA** — eRank / keyword-market metrics such as searches, clicks, CTR, competition and keyword difficulty.
2. **OBSERVED SEARCH TERMS** — real search phrases that have already brought visits to Vanton Neckwear listings in Etsy Stats.
3. **VALIDATED KEYWORDS** — terms promoted only after repeated real performance evidence (click/order/profit where available).

Observed terms are evidence, not automatic tags. Search volume is need evidence, not buyer need itself.

## Repository Structure

- `market-data/` — imported keyword datasets.
- `etsy-search-terms/` — real search terms observed in Etsy Stats.
- `rules/` — tag-selection and evidence-handling rules.
- `validated-keywords/` — keywords promoted after repeated performance validation.
- `listing-history/` — future listing-level keyword/test history.

## Active Listing Standard — V2.0 (2026-12-23)

All new Vanton Neckwear Etsy listings follow [Listing Production V2.0](rules/listing-production-v2.0.md). V2.0 integrates buyer need, brand collections, product naming/SKU, premium US-English conversion copy, accurate specifications, visual strategy and post-publication learning within the existing workflow. For keyword strategy, retain [V1.1](rules/tag-selection-v1.1.md) and [V1.2 Google Trends supplement](rules/tag-selection-v1.2-google-trends.md), with the seller-confirmed [V2.1 live eRank workflow](rules/tag-selection-v2.1-live-erank.md) as the current operational keyword standard (2026-12-28).

This is a public repository: keep private order, customer, payment, cost and confidential performance data outside it; only archive public-safe evidence and test summaries.

## Default Tag Selection Flow

`PRODUCT TRUTH + BUYER NEED -> GITHUB EVIDENCE -> PRODUCT-SPECIFIC CANDIDATES -> LIVE ERANK BULK QUERY -> METRIC COMPARISON -> GOOGLE TRENDS + SHOP EVIDENCE -> 13 TAGS -> GITHUB TEST RECORD -> PUBLISH -> OBSERVE -> VALIDATE`

The default is one live eRank batch of up to 20 relevant candidates per new listing, within available quota. Record actual successful query results or an explicit UNAVAILABLE status, not assumed metrics.

No keyword may override product truth. Irrelevant, trademark-risk, unsupported material/style/size, or wrong-product-type terms are excluded even if they generated traffic.

## Current Baseline

- Market dataset: `2026-09-07` Vanton Neckwear shop keyword export, 216 keyword rows.
- Observed buyer search terms: `2026-09-07` Etsy Stats screenshots, normalized and deduplicated into a working observed-search dataset.

This repository is intended to be updated whenever new Etsy Search Terms, eRank exports, listing performance data, or order evidence becomes available.

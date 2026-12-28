# Vanton Neckwear — Live Keyword Selection V2.1

Effective: 2026-12-28
Status: **ACTIVE** for each new Vanton Neckwear Etsy listing. Seller-confirmed workflow (2026-12-28).

V2.1 is the operational keyword component of [Listing Production V2.0](listing-production-v2.0.md). It builds on [V1.1](tag-selection-v1.1.md) and [V1.2 Google Trends](tag-selection-v1.2-google-trends.md). It changes how the existing keyword step obtains and evaluates evidence, not the overall production sequence, buyer-need loop, or LOS. No additional agent, gate or numeric scoring model.

## Required seven-step workflow

### 1. Retrieve relevant historical evidence from GitHub
Read the applicable repository sources: `market-data/`, `etsy-search-terms/`, `validated-keywords/`, and relevant `listing-history/`. Prefer recent, product-relevant evidence; distinguish a validated term, a directly observed shop search phrase, historical market metrics and an earlier unvalidated draft. Do not use the known invalid file `7月28日灯(1).xlsx`.

### 2. Build a product-specific candidate pool
Use actual product facts, real buyer need, intended recipient, purchase scenario, and unmet gap. Include precise product, verified material/color/pattern, relevant occasion, gift intent and long-tail expressions. Aim for 20 distinct and relevant query candidates, including relevant historical terms and new buyer-language candidates. Do not pad the batch with unrelated terms; use fewer if fewer are genuinely relevant. Never change product truth or use misleading brands, materials, sizes, sets, or styles to chase popularity.

### 3. Query the current eRank data in a bulk batch
For each new listing, default to a live batch in the authenticated eRank Bulk Keyword Tool (Etsy marketplace, USA). Reuse the seller's authorized existing project browser session when accessible, at https://members.erank.com/bulk-keyword-tool; a connected eRank service may also be used if available and authorized. Do not request credentials in chat, change the linked shop, account plan or billing, purchase extra quotas, or bypass site controls.

The 2026-12-28 observed web interface permitted up to 20 terms per batch and showed a daily quota of 100 searches remaining; read the actual current limit and account status rather than treating those numbers as permanent. Run one useful batch per new listing by default. Only use further batches when the information will materially improve the decision and there is remaining authorized quota. Use the fewest reasonable lookups, and reuse suitable current evidence where duplicate research would not add value.

Read the results after submitting; only call the data LIVE CHECKED if the query actually succeeded. If the session, quota, tool, or result is unavailable, record UNAVAILABLE and the actual reason, use relevant dated evidence as a fallback, and distinguish unverified inferred alternatives. Do not silently report old metrics as current.

### 4. Compare actual eRank values
Evaluate each eligible candidate with the fields eRank actually provides: US Etsy estimated searches, estimated clicks, CTR, competition and other relevant fields where available. Record the exact query date, marketplace, country, reporting period/metric definition if displayed, and source. Preserve distinct cases: missing/suppressed, zero, historical, and current measured/estimated values. Never manufacture metrics or substitute assumptions.

Relevance and buyer intent come before volume; compare search/click demand, CTR and competition together. Do not use high CTR or low competition alone as proof of actual purchases or an underserved need. Keep materially useful related or near-synonymous terms if evidence and distinct buyer language justify their presence; avoid pointless duplication. Prefer qualified historical shop evidence among equally relevant terms. Do not invent fixed numerical weights.

### 5. Supplement with US Google Trends and store performance
Use [V1.2 Google Trends protocol](tag-selection-v1.2-google-trends.md) to compare relevant product terms and seasonal patterns when available. Log actual comparison scope and date; if unable to retrieve results, record UNAVAILABLE. Trends measures relative Google search interest, not Etsy search volume or conversion.

Compare with the shop's dated observed search terms and repeatable sales or qualified traffic evidence for relevant product families. A product's historical sale is not evidence that each of its tags generated that sale. Distinguish MARKET, TREND, OBSERVED, INFERRED and VALIDATED; keep missing attribution, conversion, ad and profit data unknown. Use Marketplace Insights when available and justified by the decision; this complements the confirmed seven-step workflow rather than requiring redundant research.

### 6. Select the most appropriate 13 tags
Choose exactly 13 distinct English tags, each no more than 20 characters including spaces. Use the user's product truth, qualified intent, and evidence to construct one balanced set, not a popularity list. Relevance outranks raw search volume or competition. Related tags can coexist when each adds meaningful coverage; do not force a fixed number from each class. Front-load the best-supported relevant candidates for review convenience; tag order is not a proven Etsy ranking factor. Validate tag lengths, title under 140 characters, appropriate category/attributes and no unsupported claims. Include the comma-separated copy-ready tags and a concise evidence table/summary separate from the buyer-facing copy.

### 7. Archive the selection and traceable evidence in GitHub
Record the listing draft or test in `listing-history/` using a stable product name, proposed SKU (or actual listing ID if known), date and version, final title, exactly 13 tags, primary buyer need, actual source and query date, geography/marketplace, candidate comparison, chosen/rejected reasons, evidence status and next test decision. Where allowed, record available search/click/CTR/competition values with their reporting period; otherwise retain a public-safe source reference and note that underlying data is private. This public repository is not a place to publish private customer, account, order, payment, pricing/cost or detailed confidential performance data, authentication details, or restricted third-party raw exports. Keep those in authorized private storage; archive public-safe selection notes and permitted summary evidence only.

Use the existing V2.0 post-publication learning process. Observe meaningful 7/14/30-day windows when possible, distinguish organic/ads, preserve before/after evidence, and update the decision after sufficient real data. Never promote a term to VALIDATED without evidence for the specific claim.

## Default internal evidence format

| Keyword | Searches | Clicks | CTR | Competition | Source / date / marketplace / geo / reporting period | Evidence class | Selection reason |
|---|---:|---:|---:|---:|---|---|---|

The table is for internal review, not buyer-facing Etsy prose. Use public-safe summaries for GitHub and never invent numbers. If an exact source value is restricted or unavailable, mark accordingly. Record eRank batch status and Google Trends status explicitly.

## Cost stop and integrity

Stop research when additional information will not change the decision (KILL/HOLD, EXPLORE, PRIORITY TEST). User confirmation of this workflow authorizes keyword research within normal available account limits, not paid upgrades, publication or edits to live Etsy listings, or disclosure of private data. No promises of impressions, placement, sales or profit. If critical product facts or eligibility remain unknown, hold rather than force a listing.


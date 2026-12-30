# Gamblee Bonus Research contract

**Default research priority (Core 1.85.39+, policy revision 20261216):** GB (UK), IE, CA and US, including supported Canadian/US subdivisions, subject to actual brand eligibility. AU, NZ and ZA are secondary: research them only when explicitly requested and permitted by the applicable native contract. Preserve existing records; do not retire them by omission or infer an availability restriction from their lower priority. This is editorial scope only, not a change to supported market/currency vocabularies, native importer validation or public listings. If an older synchronized snapshot still names AU as a default priority, follow this updated research-scope guidance while preserving the native schema and validation rules.

## Regional eligibility for Bonuses and Promotions

From Core 1.85.149 (policy 20261230), use the brand review’s confirmed countries, subdivisions and applicable products. A campaign may narrow that coverage only when its terms explicitly limit geography. Keep unknown coverage unknown and preserve brand restrictions. Neither fiat currencies nor crypto tokens establish geography. Do not require a statement covering all registered players.

- Bonus 1.7 · When terms give no location limit, omit `market` or use `"market": ""` with empty country and subdivision lists. Use a named country or subdivision for a stated restriction. Reserve `"GLOBAL"` with `included_countries` for several expressly named countries with identical terms.
- Promotion 1.4 · Use `"markets": []` when the terms give no location limit. Preserve stated campaign limits and verify participation for each brand in a network campaign.
- Keep the advertised currency or token, including USDT. Never convert amounts or copy the review’s country list into the campaign. Conditions such as a first or second deposit belong in the offer terms.
- If terms suggest unresolved geographic exclusions, flag them for review. Keep existing explicit restrictions on refresh until verified. If an older validator rejects inheritance, report the version mismatch. Do not invent a market to pass validation. Event rules are unchanged.

Public, read-only snapshot for external AI assistants researching and preparing Gamblee Bonus Offer JSON.

## Start here

- [Authoring contract](authoring-contract.json) — canonical Bonus Research JSON contract, supported mechanics, current taxonomy vocabulary and example shapes.
- Use one offer per advertised currency, vertical and distinct set of conditions. Multiple campaigns can share a currency and vertical.
- Market and currency are independent.
- Never force-fit an unsupported mechanic. Return it in `schema_gaps` as `unsupported_but_fixable`.
- Do not research or output markets prohibited for public Bonus Offer publication.
- Use official/current evidence and include source URLs.
- Reading this repository cannot write to Gamblee or publish offers.

## Source and freshness

The WordPress source route is:

`/wp-json/gamblee-core/v1/bonuses/authoring-contract`

GitHub stores a public snapshot so assistants do not need a WordPress login or WPVibe connection. The repository's scheduled sync refreshes the snapshot when the public endpoint is available. If the endpoint is temporarily unavailable, the last good GitHub snapshot is retained.

For each research or repair task, retrieve the latest applicable authoring contract and READMEs (this repository's root README and the relevant namespace README) from the current default branch. Use the GitHub snapshot first; use the corresponding read-only WordPress REST contract route only if the GitHub snapshot is unavailable or demonstrably outdated. Use WPVibe for authenticated Gamblee record lookups and importer validation, and for imports only when explicitly authorized by the user. The live native importer remains authoritative for validation.

## Casino editor import destination (Core 1.85.149+)

A complete standalone Bonus Research JSON file is **not** a combined Bonus/Promotion envelope. Keep its native root keys: `schema_version: "1.7"`, `brand_id`, `researched_at`, `taxonomy_additions`, `brand_availability_changes`, `offers[]`, `bonus_reconciliation[]`, and `schema_gaps[]`. Follow the linked authoring contract for all nested fields and supported types.

With Gamblee Core **1.85.149 or newer installed**, use **WordPress → edit Casino → Research JSON Import → Offers → Upload research JSON**, or paste the complete file contents. The combined screen recognizes standalone Bonus v1.7 and routes it to the native Bonus validator. Click **Check campaigns**, inspect all holds and errors, and only then explicitly click **Import approved campaigns**. A file selection never imports data.

The combined research prompt still produces `{ "bonus": {…}, "promotion": null, "coverage": {…}, "geo_changes": {…} }`. This is a **transport envelope**, not the native Bonus schema. A standalone Bonus file does not establish that every target market was researched; the UI warns when a coverage report is absent.

On older Core releases, the combined screen can reject standalone Bonus JSON or incorrectly require v1.5. Use the original individual Bonus importer until Core 1.85.149 is installed. Always defer to the actual live WordPress validator; never rewrite or drop fields merely to bypass it.

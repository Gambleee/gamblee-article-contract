# Gamblee Promotion Research contract

**Default research priority (Core 1.85.39+, policy revision 20261216):** GB (UK), IE, CA and US, including supported Canadian/US subdivisions, subject to actual brand eligibility. AU, NZ and ZA are secondary: research them only when explicitly requested and permitted by the applicable native contract. Preserve existing records; do not retire them by omission or infer an availability restriction from their lower priority. This is editorial scope only, not a change to supported market/currency vocabularies, native importer validation or public listings. If an older synchronized snapshot still names AU as a default priority, follow this updated research-scope guidance while preserving the native schema and validation rules.

## Regional eligibility for Bonuses and Promotions

From Core 1.85.149 (policy 20261230), use the brand review’s confirmed countries, subdivisions and applicable products. A campaign may narrow that coverage only when its terms explicitly limit geography. Keep unknown coverage unknown and preserve brand restrictions. Neither fiat currencies nor crypto tokens establish geography. Do not require a statement covering all registered players.

- Bonus 1.7 · When terms give no location limit, omit `market` or use `"market": ""` with empty country and subdivision lists. Use a named country or subdivision for a stated restriction. Reserve `"GLOBAL"` with `included_countries` for several expressly named countries with identical terms.
- Promotion 1.4 · Use `"markets": []` when the terms give no location limit. Preserve stated campaign limits and verify participation for each brand in a network campaign.
- Keep the advertised currency or token, including USDT. Never convert amounts or copy the review’s country list into the campaign. Conditions such as a first or second deposit belong in the offer terms.
- If terms suggest unresolved geographic exclusions, flag them for review. Keep existing explicit restrictions on refresh until verified. If an older validator rejects inheritance, report the version mismatch. Do not invent a market to pass validation. Event rules are unchanged.

Public, read-only snapshot for external AI assistants researching Gamblee Promotion JSON.

- Read the [authoring contract](authoring-contract.json) and this README before researching. For each research or repair task, retrieve the latest applicable authoring contract and READMEs (this repository's root README and the relevant namespace README) from the current default branch. Use the GitHub snapshot first; use the corresponding read-only WordPress REST contract route only if the GitHub snapshot is unavailable or demonstrably outdated. Use WPVibe for authenticated Gamblee record lookups and importer validation, and for imports only when explicitly authorized by the user. The live native importer remains authoritative for validation.
- Scheduled competitive/playable tournaments, leaderboards, races and freerolls route to Event JSON.
- Prize draws, raffles, giveaways, mystery boxes, wheels, cashback, loyalty and non-competitive missions remain Promotions.
- The WordPress source route is `/wp-json/gamblee-core/v1/promotions/authoring-contract`.
- The scheduled sync refreshes this snapshot after the route is deployed.

## Casino editor import destination (Core 1.85.149+)

The native Promotion Research contract uses `schema_version: "1.4"` and root `promotions[]` and `promotion_reconciliation[]` arrays. Keep the full schema from the linked authoring contract rather than inventing a combined format.

With Gamblee Core **1.85.149 or newer installed**, standalone Promotion v1.4 JSON can be uploaded or pasted under **edit Casino → Research JSON Import → Offers**. It is wrapped internally for transport and validated through the native Promotion importer before a separate, explicit **Import approved campaigns** action.

For combined research, return the native promotion payload as the `promotion` value of `{ "bonus": null, "promotion": {…}, "coverage": {…}, "geo_changes": {…} }`. The two native payloads retain their individual schema versions. Event research is never included in the combined importer; use the standalone Event importer.

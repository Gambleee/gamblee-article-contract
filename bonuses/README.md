# Gamblee Bonus Research contract

**Default research priority (Core 1.85.39+, policy revision 20261216):** GB (UK), IE, CA and US, including supported Canadian/US subdivisions, subject to actual brand eligibility. AU, NZ and ZA are secondary: research them only when explicitly requested and permitted by the applicable native contract. Preserve existing records; do not retire them by omission or infer an availability restriction from their lower priority. This is editorial scope only, not a change to supported market/currency vocabularies, native importer validation or public listings. If an older synchronized snapshot still names AU as a default priority, follow this updated research-scope guidance while preserving the native schema and validation rules.

## Bonus research and updates

**Bonus JSON v1.7 · policy 20261231 · Core 1.85.159**

Read the [current contract](authoring-contract.json) before each task. Check the installed Bonus policy before relying on partial updates. Earlier versions also accept v1.7 and can erase omitted fields. If the installed policy predates 20261231 or cannot be verified, keep the full existing record intact and flag any update that depends on the new behaviour. Never submit `clear_fields` to an older importer. New research can still proceed.

### Research the offer

- Verify the trigger, customer and device restrictions, deposit, spend, opt-in and code rules. Check excluded payments and any stated card prefixes, timing, recurring days and each deposit stage. Keep the qualification deadline separate from reward expiry. Record both the value and unit.
- Check every applicable reward against `component_specs`. Capture guaranteed amounts, release batches, named eligible games, wagering multiplier and base, maximum bet, and cashout status, basis and limits. For betting, check qualifying and reward odds, splits, stake return, excluded markets, tiers and payout basis. Check ticket quantities and values, cashback basis and caps, and external reward details when applicable.
- Omit unverified optional facts. Silence does not establish zero wagering or an unlimited cashout. Only use the contract’s documented spin valuation exception. For variable rewards use `analysis.status = "not_calculable"`, a factual `copy.display_offer` and an `analysis.reason`. Never present a possible prize as guaranteed.
- Only propose missing eligible games and excluded payment methods in `taxonomy_additions`. Source any known code directly from the operator and include its official page in the evidence.

### Let Gamblee generate the cards and scores

Always set `copy.card_primary`, `copy.card_secondary` and `copy.card_terms` to `null`. This applies to every Bonus, including variable rewards. Use `copy.display_offer` for the canonical validation summary only. Record the verified full conditions in `copy.terms` on new offers. When conditions change, supply the complete revised terms. Never write a manual label, rating or penalty. Omit `qualification.scoring_penalties` and `taxonomy_additions.scoring_penalty` or leave both arrays empty.

### Refresh an existing Bonus

1. Match the saved brand and `offer_key`. Preserve the existing ID, product, currency and geographical limits. Include the required title, currencies, vertical, bonus types, analysis status and complete current evidence. Only submit actionable changes.
2. Omit uncertain optional fields and untouched components, including the code fields if the code requirement is unknown. A verified `0` or `false` changes stored data. A false reward switch removes that reward. Setting `multi_step.enabled` to `false` removes every step. Both `none` and `required_unspecified` remove a previously displayed code.
3. Include all retained entries when replacing a list, including every stage or tier. A blank value or empty list is not a deletion request. For a confirmed removal on an existing Bonus, select the exact path from the contract’s `clear_fields` list and omit that field from the submitted values. For example, `"clear_fields": ["schedule.available_until"]` removes a verified obsolete end date. A removed duration or multiple also clears its paired unit or basis.
4. Review the native validation preview for removed rows and dependent details that no longer apply. Resolve conflicts before importing. Never manufacture a value just to pass validation.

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

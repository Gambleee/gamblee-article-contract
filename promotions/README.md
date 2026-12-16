# Gamblee Promotion Research contract

**Default research priority (Core 1.85.39+, policy revision 20261216):** GB (UK), IE, CA and US, including supported Canadian/US subdivisions, subject to actual brand eligibility. AU, NZ and ZA are secondary: research them only when explicitly requested and permitted by the applicable native contract. Preserve existing records; do not retire them by omission or infer an availability restriction from their lower priority. This is editorial scope only, not a change to supported market/currency vocabularies, native importer validation or public listings. If an older synchronized snapshot still names AU as a default priority, follow this updated research-scope guidance while preserving the native schema and validation rules.

Public, read-only snapshot for external AI assistants researching Gamblee Promotion JSON.

- Read the [authoring contract](authoring-contract.json) and this README before researching. For each research or repair task, retrieve the latest applicable authoring contract and READMEs (this repository's root README and the relevant namespace README) from the current default branch. Use the GitHub snapshot first; use the corresponding read-only WordPress REST contract route only if the GitHub snapshot is unavailable or demonstrably outdated. Use WPVibe for authenticated Gamblee record lookups and importer validation, and for imports only when explicitly authorized by the user. The live native importer remains authoritative for validation.
- Scheduled competitive/playable tournaments, leaderboards, races and freerolls route to Event JSON.
- Prize draws, raffles, giveaways, mystery boxes, wheels, cashback, loyalty and non-competitive missions remain Promotions.
- The WordPress source route is `/wp-json/gamblee-core/v1/promotions/authoring-contract`.
- The scheduled sync refreshes this snapshot after the route is deployed.

## Casino editor import destination (Core 1.85.06+)

The native Promotion Research contract uses `schema_version: "1.4"` and root `promotions[]` and `promotion_reconciliation[]` arrays. Keep the full schema from the linked authoring contract rather than inventing a combined format.

With Gamblee Core **1.85.06 or newer installed**, standalone Promotion v1.4 JSON can be uploaded or pasted under **edit Casino → Research JSON Import → Offers**. It is wrapped internally for transport and validated through the native Promotion importer before a separate, explicit **Import approved campaigns** action.

For combined research, return the native promotion payload as the `promotion` value of `{ "bonus": null, "promotion": {…}, "coverage": {…}, "geo_changes": {…} }`. The two native payloads retain their individual schema versions. Event research is never included in the combined importer; use the standalone Event importer.

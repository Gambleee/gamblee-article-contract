# Gamblee Event Research contract

**Default research priority (Core 1.85.39+, policy revision 20261216):** GB (UK), IE, CA and US, including supported Canadian/US subdivisions, subject to actual brand eligibility. AU, NZ and ZA are secondary: research them only when explicitly requested and permitted by the applicable native contract. Preserve existing records; do not retire them by omission or infer an availability restriction from their lower priority. This is editorial scope only, not a change to supported market/currency vocabularies, native importer validation or public listings. If an older synchronized snapshot still names AU as a default priority, follow this updated research-scope guidance while preserving the native schema and validation rules.

Public, read-only snapshot for external AI assistants researching Gamblee Event JSON.

- Read the [authoring contract](authoring-contract.json) and this README before researching. For each research or repair task, retrieve the latest applicable authoring contract and READMEs (this repository's root README and the relevant namespace README) from the current default branch. Use the GitHub snapshot first; use the corresponding read-only WordPress REST contract route only if the GitHub snapshot is unavailable or demonstrably outdated. Use WPVibe for authenticated Gamblee record lookups and importer validation, and for imports only when explicitly authorized by the user. The live native importer remains authoritative for validation.
- Event covers slot/casino tournaments, freerolls, leaderboards, races and similar scheduled competitive/playable campaigns.
- Exclude ordinary standalone poker tournaments; cover a genuine tournament series as one campaign, not its individual tournaments.
- Prize draws/giveaways remain Promotions.
- The WordPress source route is `/wp-json/gamblee-core/v1/events/authoring-contract`.
- The scheduled sync refreshes this snapshot after the route is deployed.

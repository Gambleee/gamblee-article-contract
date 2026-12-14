# Gamblee Promotion Research contract

Public, read-only snapshot for external AI assistants researching Gamblee Promotion JSON.

- Prefer this GitHub snapshot for research.
- Scheduled competitive/playable tournaments, leaderboards, races and freerolls route to Event JSON.
- Prize draws, raffles, giveaways, mystery boxes, wheels, cashback, loyalty and non-competitive missions remain Promotions.
- The WordPress source route is `/wp-json/gamblee-core/v1/promotions/authoring-contract`.
- The scheduled sync refreshes this snapshot after the route is deployed.

## Casino editor import destination (Core 1.85.06+)

The native Promotion Research contract uses `schema_version: "1.4"` and root `promotions[]` and `promotion_reconciliation[]` arrays. Keep the full schema from the linked authoring contract rather than inventing a combined format.

With Gamblee Core **1.85.06 or newer installed**, standalone Promotion v1.4 JSON can be uploaded or pasted under **edit Casino → Research JSON Import → Offers**. It is wrapped internally for transport and validated through the native Promotion importer before a separate, explicit **Import approved campaigns** action.

For combined research, return the native promotion payload as the `promotion` value of `{ "bonus": null, "promotion": {…}, "coverage": {…}, "geo_changes": {…} }`. The two native payloads retain their individual schema versions. Event research is never included in the combined importer; use the standalone Event importer.

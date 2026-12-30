# Gamblee Article authoring contract

Public, read-only snapshots for external AI assistants preparing Gamblee Article ZIP packages and checking existing Gamblee news coverage. **No WordPress login or WPVibe connection is needed to read this repository.**

## Affiliate programme reviews

Use the [affiliate research contract](affiliates/authoring-contract.json) for the WordPress Affiliates taxonomy. Read `x-research`, copy the fictional object under `examples[0]` and replace its values with verified public information. Validate each profile against the complete JSON Schema. Deliver one JSON file per existing term slug.

Core 1.85.53 adds `terms.duration` for per-player revenue share while the partnership remains active. Keep it separate from `terms.tail` after termination. Theme 1.7.185 displays current brand registrations from Gamblee. Do not supply licences in affiliate JSON. Use **Control Centre → Affiliate Programmes → Import JSON** to validate the slug. **Import & publish** makes the review public and requires explicit authorisation. For private drafts use the term editor. Earlier Core versions reject the new field.

## Start here

1. [Authoring contract](authoring-contract.json) — the authoritative Article JSON schema, import rules, example, packaging instructions, and lookup guidance.
2. [Editorial guidelines](editorial-guidelines.md) — **required for every article**: natural internal links, restrained featured images, factual prose, and pre-delivery quality checks.
3. [Coverage index](coverage-index.json) — published Gamblee Articles for duplicate-story detection, meaningful-update checks, and internal-link discovery. The file is created after the first successful sync against a Core version exposing the coverage endpoint.
4. [Vocabulary index](vocabulary/index.json) — available dimensions and counts.
5. Open the required canonical vocabulary file(s):
   - [Verticals](vocabulary/verticals.json)
   - [Geographies](vocabulary/geographies.json)
   - [Topics](vocabulary/topics.json)
   - [Subjects](vocabulary/subjects.json)
   - [Entities](vocabulary/entities.json)
   - [Channels](vocabulary/channels.json)
   - [Editorial types](vocabulary/editorial_types.json)

## Article visualisations

[Visual authoring guide](article-visuals.md) · [Schema 1.2 release contract](contracts/authoring-contract-v1.2.json) · [Five example fragments](examples/article-visuals.json)

The optional `visuals` field supports frameless statistic cards, bar charts, line charts, donut charts and timelines. Use it when the [active contract](authoring-contract.json) includes `schema.properties.visuals` and accepts version 1.2 or 1.3. Omit the field and its placement markers on 1.1.

## Social embeds

[Authoring guide](article-embeds.md) · [Schema 1.3 release contract](contracts/authoring-contract-v1.3.json) · [X and YouTube examples](examples/article-embeds.json)

Use the original public post or video where the wording or footage adds evidence. Set `schema_version` to `"1.3"` and supply structured `embeds` only after the active destination advertises the field. Version 1.3 also supports the five data visuals. On earlier versions keep the source as a normal descriptive link. A versioned contract alone does not confirm installation.

## For the News Sweeper

- Retrieve `authoring-contract.json`, **`editorial-guidelines.md`**, `coverage-index.json`, and the relevant canonical vocabularies from this **public GitHub repository**, not through WPVibe. Read editorial guidelines before drafting any Article.
- Before recommending a story, compare the underlying event/development against `coverage-index.json`; do not rely on headline wording alone.
- Treat candidates as `New`, `Already Covered`, or `Meaningful Update`. A repeated report of the same underlying event is not a new story.
- Use matching existing Article URLs from the coverage index as internal-link candidates when writing a genuine update or closely related story. **Bury links naturally inside relevant sentences; no artificial introductions, forced link count, or link announcements.** Follow `editorial-guidelines.md` for full rules.
- The public coverage index contains **published Articles only**. Draft titles/excerpts are deliberately not mirrored to this public repository.
- Use exact canonical vocabulary `slug` values. Never invent classifications or extra fields.
- For brand/entity lookups, search within [entities.json](vocabulary/entities.json) for the name and use the matching slug (for example `brand-betway`); check ambiguity before choosing.
- Generate one `article.json` compliant with the `schema` object in the authoring contract.
- Package `article.json` at the ZIP root with no more than one optional local featured image. Use the contract's supported image instructions. **Prefer appropriately licensed real photographs; when generating, use restrained, minimal single-subject images—no collages, fake screenshots or fabricated branding.**
- The existing authenticated Gamblee WordPress importer validates the ZIP and creates **drafts only**. Reading this repository cannot publish or modify the website.

## Source and freshness

Live WordPress is the source of truth. GitHub stores static public snapshots so external assistants can read current Gamblee metadata without a WordPress session or WPVibe.

The [sync workflow](.github/workflows/sync-wordpress-snapshots.yml) refreshes snapshots from `https://www.gamblee.com` every three hours and can also be run manually. It updates files only when their contents changed.

WordPress source routes:
- `/wp-json/gamblee-core/v1/articles/authoring-contract`
- `/wp-json/gamblee-core/v1/articles/vocabulary`
- `/wp-json/gamblee-core/v1/articles/vocabulary/{dimension}`
- `/wp-json/gamblee-core/v1/articles/coverage-index`

The coverage route is paginated and exposes only public metadata for published `news` posts. The GitHub sync combines all pages into one stable `coverage-index.json` snapshot.

If the importer rejects a slug or field, stop and check the latest synchronized contract/vocabulary rather than bypassing importer validation. Use the public WordPress REST source only if the corresponding GitHub snapshot is unavailable or demonstrably outdated; a failed sync alone does not invalidate a still-current snapshot.

## Security and performance

Only public authoring metadata, canonical term names/slugs, and metadata from already-published Articles are mirrored. No importer, private draft content, credentials, or write API is mirrored.

Synchronization runs in GitHub Actions rather than WordPress cron. The public WordPress endpoints are read-only and cacheable; no sync call creates WordPress rows, purges caches, or starts background registry/review work.


## Offer Research contracts

Bonus, Promotion and Event research each have a public contract namespace:

- [Bonus Research authoring contract](bonuses/authoring-contract.json) · [instructions](bonuses/README.md)
- [Promotion Research authoring contract](promotions/authoring-contract.json) · [instructions](promotions/README.md)
- [Event Research authoring contract](events/authoring-contract.json) · [instructions](events/README.md)

For each research or repair task, retrieve the latest applicable authoring contract and READMEs (this repository's root README and the relevant namespace README) from the current default branch. Use the GitHub snapshot first; use the corresponding read-only WordPress REST contract route only if the GitHub snapshot is unavailable or demonstrably outdated. Use WPVibe for authenticated Gamblee record lookups and importer validation, and for imports only when explicitly authorized by the user. The live native importer remains authoritative for validation. Retrieve large contracts in bounded sections if needed; a truncated tool response does not itself mean a GitHub snapshot is outdated.

The scheduled snapshot workflow refreshes all three offer contracts from their public WordPress REST routes every three hours. If one route is temporarily unavailable, the last good GitHub snapshot is retained.

### Research market priorities

**Default research priority (Core 1.85.39+, policy revision 20261216):** GB (UK), IE, CA and US, including supported Canadian/US subdivisions, subject to actual brand eligibility. AU, NZ and ZA are secondary: research them only when explicitly requested and permitted by the applicable native contract. Preserve existing records; do not retire them by omission or infer an availability restriction from their lower priority. This is editorial scope only, not a change to supported market/currency vocabularies, native importer validation or public listings. If an older synchronized snapshot still names AU as a default priority, follow this updated research-scope guidance while preserving the native schema and validation rules.

### Bonus and Promotion eligibility

Core 1.85.149 uses the saved brand review for geographical and product coverage. Explicit campaign limits can narrow it. Leave unstated Bonus markets blank and Promotion markets empty. A currency or token never supplies a country. No all-player statement is required. Leave unknown coverage unknown. See the [Bonus](bonuses/README.md) and [Promotion](promotions/README.md) instructions for field examples. Event rules are unchanged.

### Which Offer JSON goes where?

- **Standalone Bonus v1.7** — native `offers[]`, `bonus_reconciliation[]` and other Bonus contract keys. In Core **1.85.149+**, upload/paste in **Casino editor → Research JSON Import → Offers**, then **Check campaigns** and explicitly **Import approved campaigns**. The Bonus validator remains authoritative.
- **Standalone Promotion v1.4** — native `promotions[]` and `promotion_reconciliation[]`. In Core **1.85.149+**, use the same Offers panel; it routes to the Promotion validator.
- **Combined Casino research response** — a transport envelope with `bonus` (native v1.7 object or null), `promotion` (native v1.4 object or null), `coverage`, and `geo_changes`. The latter two are not passed into the native importers; geo changes require separate authorization.
- **Event research** — only the standalone Event importer; never mix a non-null Event into a combined Bonus/Promotion response.

These workflows depend on the indicated Core version being **installed**, not merely available in a ZIP. File selection never saves or publishes; validator preflight and a separate explicit import action are required. If a live importer rejects a document, check its current native contract and error details rather than silently reshaping a valid canonical JSON file.

## Required subject and entity classification

Before authoring, consult the latest canonical subjects and entities vocabularies. Include every directly relevant existing subject and entity slug in context.subjects and context.entities. Search both vocabularies even for general news; Article Tags and topics are not substitutes. Empty arrays are valid only when lookup finds no directly relevant canonical term. Never invent terms or attach incidental or generic classifications merely to fill a field.

Use [canonical subjects](vocabulary/subjects.json) and [canonical entities](vocabulary/entities.json). Review the classifications before delivery so articles can appear on the corresponding comparison pages.

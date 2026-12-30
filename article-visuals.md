# Article visualisations

Use these fields when the [active authoring contract](authoring-contract.json) accepts schema 1.2 or 1.3 and includes `schema.properties.visuals`. A 1.1 importer rejects the new field. For an older importer, omit both the field and the markers. Keep the important facts in the reporting.

The [versioned 1.2 contract](contracts/authoring-contract-v1.2.json) documents the release. The [example fragment](examples/article-visuals.json) contains illustrative data and reserved example URLs. It shows the two relevant fields only. Never submit that fragment as an article or use its figures or citations as evidence.

## Choosing a visual

Choose the smallest visual that makes a comparison, trend, proportion or sequence easier to understand. Most short stories will need none. Avoid displaying the same data in several formats unless each answers a distinct question.

| Type | Suitable use | Inputs |
| --- | --- | --- |
| `stats` | One to four headline figures | `items` with a distinct `label`, formatted text `value`, optional `detail` and `tone` |
| `bar` | Comparing up to twelve categories with a common unit | `labels`, one or two `series`, optional `tones` for the first series |
| `line` | A trend over two to twenty-four equally spaced periods | Chronological `labels`, one or two `series` |
| `donut` | Two to eight mutually exclusive parts of a complete total | `items` with a distinct `label`, numeric `value` and optional `tone`. The renderer calculates the total and shares |
| `timeline` | Two to twenty events with verified dates | Chronological `events` with `date` in YYYY-MM-DD format, `title` and optional `detail`, `status` and `tone` |

## Placing a visual

1. Set `schema_version` to `"1.2"` or `"1.3"`. Use 1.3 when combining visuals with [social embeds](article-embeds.md). Supply up to ten entries in the optional root `visuals` array.
2. Give each entry a unique `id`, a `type`, a concise `title`, the type-specific fields and one to eight `sources`. Each source needs a meaningful `label` and a distinct, direct HTTPS `url`. Use `subtitle` for units and period and `note` for methodology, limitations or attribution. Text fields accept plain text only.
3. Insert one top-level paragraph such as `<p>{{visual:market-share}}</p>` in `content_html` next to the relevant reporting. Here the ID is `market-share`. Begin each ID with a lowercase letter. Use lowercase letters, digits and single hyphens, up to 48 characters. Keep each marker alone in a plain paragraph. An unused ID, missing, duplicate, malformed or nested marker blocks import.
4. Keep the existing package layout with `article.json` and the optional local featured image at the ZIP root. All five types are rendered by Gamblee. Do not supply chart images, SVG, scripts, stylesheets or extra ZIP files.

## Figures and evidence

- Use the original release, filing, dataset, court record or public statement when available. Credit independent reporting when it supplied the evidence. Verify every figure or date against the cited source. Label company claims and future dates explicitly.
- Give the jurisdiction, comparison period, currency, units and denominator where relevant. Report like-for-like figures. State how any derived value was calculated and identify material rounding or coverage gaps.
- A series needs a unique `label` and numeric `values` in the same order and quantity as `labels`. The first series is the focus. The second is the comparison baseline. Use the same unit for both. Supply a value for every category. An unknown value cannot be represented by zero.
- Bar, line and donut values must be finite numbers between 0 and 1,000,000,000,000. Use `prefix` and `suffix` for units and `decimals` from 0 to 4, with enough precision for all values. The default is 0. Use a table or prose for negative values or unevenly spaced time intervals.
- A donut needs a positive total. Include all categories in the denominator. Preserve the underlying values so the chart and its expandable table reconcile. For a timeline, distinguish proposals, decisions, effective dates and deadlines.
- Optional tones are `blue`, `gold`, `sage`, `peach`, `slate`, `purple`, `teal` and `rose`. For comparisons by vertical use gold for Casino, sage for Betting, blue for Poker and peach for Bingo. A bar chart's optional `tones` list needs one entry per category.
- Include visual titles, captions, labels and events in the canonical subject and entity review. Verify source links, labels, totals, units, chronology and marker positions during preflight. Cross-field checks in the importer supplement JSON Schema validation.

# Gamblee Article Editorial Guidelines

These rules apply to every Gamblee news Article prepared using `authoring-contract.json`. The contract remains authoritative for schema, taxonomies and ZIP packaging; this document governs editorial presentation. Read this file before drafting an Article.

## Reporting and prose

- Lead with the actual verified development. Write concise, factual, source-led news copy, not marketing copy or gambling advice.
- Distinguish confirmed facts, allegations, company claims, independent research, and analysis. Describe proposals as proposals and pending proceedings as unresolved.
- Contextually cite primary sources (regulators, courts, filings, operators, researchers) and credit original reporting. Do not imply Gamblee independently discovered a story reported elsewhere.
- No H1 in `content_html`. Use `<p>`, `<h2>`, restrained `<h3>`, and occasional natural lists. Avoid generic background, SEO padding, formulaic conclusions, artificial summaries and repeated context.

## Research depth and original editorial value

Gamblee should aim to publish the most useful, well-supported account of the development for its readers, not a rewritten summary of other gambling publications. Research independently before drafting, including originating material, relevant history, and the practical consequences.

Use these approximate reader-facing word ranges as editorial planning targets, not minimums or quotas:

| Article type | Typical depth |
| --- | ---: |
| Viral clips, comedy and concise human-interest stories | 150–300 words |
| Standard industry news | 300–500 words |
| Regulatory, legal and commercial developments | 500–800 words |
| Major scandals, player-funds crises and investigations | 600–1,200+ words |

Choose depth by significance, complexity and verified evidence, not by a fixed production target. A short complete article is preferable to a padded one. Never speculate or invent detail merely to reach the range. If a substantial story lacks evidence, keep researching, qualify what remains unknown, or defer it.

For consequential developments, investigate the applicable questions rather than mechanically inserting sections:

- What precisely happened, who is affected, when, where, and at which decision or enforcement stage? Distinguish the event date from the publication date and any effective date.
- What is the actual scope and scale (amounts, affected players or markets, relevant time period, product or technical context)? Identify the denominator, currency, and source of figures where material.
- How did the situation develop? Check the relevant earlier decisions, statements, contractual or regulatory obligations, underlying mechanism, and meaningful change from prior coverage.
- What does it mean in practice for players (money, fairness, account access, protection), operators or the market? Explain only consequences supported by evidence; separate analysis from stated facts.
- What have affected parties said or done, what remains disputed or unverified, and what specific action, correction, deadline or evidence would change the position? Seek the relevant parties' responses where practicable.
- For major player-money and integrity stories, check official policies and notices, direct player reports, regulator or court records where applicable, the operator's response, any remediation, and prior incidents that are genuinely relevant. A payout backlog is not proof of insolvency; a defect is not proof of deliberate manipulation.
- For viral stories, confirm the original creator/post, context and publication date, view or engagement figures at a stated observation date if available, and whether the content is staged, sponsored, claimed or verified. Keep it focused on the genuinely newsworthy moment.

Add material factual context, independent cross-checks, sourced comparisons, and clear explanations that improve on existing coverage. Original editorial value does not mean falsely claiming original reporting or firsthand verification. Preserve credit for reporting others actually originated.

## Visual evidence in articles

- Consider whether a visual would answer a specific reader question. Choose statistic cards for a few key figures, bars for comparable categories, a line for an evenly spaced time series, a donut for a complete breakdown or a timeline for verified milestones. A concise report can stand on its own. There is no visual quota.
- Follow the [visual authoring guide](article-visuals.md) and check the version in the [active contract](authoring-contract.json). Only use `visuals` and placement markers when the active schema supports them. Keep the principal finding in the prose.
- Place each visual next to the relevant passage. Cite the underlying evidence directly, include units, dates and denominators where relevant, and explain calculations or incomplete coverage. Preserve distinctions between allegations, proposed actions, final rulings and future effective dates.
- Verify every value, label, date and source. Review visible visual text when checking subjects and entities. Check that the graphic and the table agree and each visual has exactly one placement. Keep the same ZIP layout and featured-image requirements.

## Original posts and footage

- During a sweep, keep the direct public source URL and verify the account, timing and context. Check replies or follow-up statements for corrections. A viral clip can establish what happened on camera while leaving the circumstances or financial outcome uncertain.
- Consider a short X excerpt when exact wording matters, or an original YouTube clip when watching the moment clarifies the reporting. Use the [embed guide](article-embeds.md) only if the active contract supports version 1.3. Skip embeds that add no evidence.
- Attribute the statement and explain the material fact in the article even if the platform is unavailable. Avoid repeating an excerpt verbatim in nearby prose. Verify each named person, organisation, event and score, including text visible only in an embed.
- Keep the article readable with external media blocked. Place each marker once where it supports the reporting. Provide structured fields and a clean original URL. Do not supply player code, remote artwork or tracking parameters.

## External evidence and competitor links

Use the following source preference, subject to availability, relevance and the quality of the evidence:

1. Regulators, courts, legislation, official filings and disclosures, original research and public datasets.
2. Operator statements, official notices, published terms and policies, and direct communications from responsible parties.
3. Original public posts, videos and interviews by the people involved; treat their claims as claims, not independent confirmation.
4. Credible independent mainstream, local or specialist journalism; especially reporting that contributes original facts, interviews, documents or independent verification.
5. Competing gambling affiliates, comparison sites and other aggregators when their reporting is materially necessary or they are the originating source. Distinguish their original reporting from summaries of third-party statements.

Trace secondary coverage to the originating evidence before drafting. Prefer a direct, accessible, relevant primary source for claims it actually supports. Do not cite an affiliate's rewrite of an official statement when the exact original provides the needed evidence. If primary material is inaccessible or incomplete, report that limitation, use the best available substantiated reporting and qualify the claim; do not pretend to have read or watched an inaccessible source.

Link competitors selectively rather than by default. Credit the outlet that broke a story or supplied a material original fact, interview, analysis or document, and link its substantive reporting when needed for reader verification. Do not conceal attribution or discard important evidence solely because a source competes with Gamblee. Avoid generic commercial review, bonus-code, affiliate redirect, unrelated comparison and repeated links. Multiple reposts of one underlying statement neither need separate links nor constitute independent confirmation.

Embed each material source link where the supported fact belongs, with descriptive anchors. No arbitrary external-link count, blanket prohibition, or forced substitutions. The objective is trustworthy and useful reporting that readers can verify without repeatedly being sent to other affiliate sites. Use exact, genuinely relevant published Gamblee internal links in accordance with the internal-link rules below.

## Natural, direct writing

- State verified facts directly. Avoid formulaic contrast framing such as "not X, but Y", "not just X — it is Y", "rather than X", "more than just X", and other rhetorical reversals used merely for emphasis.
- Prefer concrete subjects, actions, dates, values and consequences. Write in an ordinary editorial voice without artificial tension, grandiose framing or obvious AI-style summaries.
- Keep genuine, evidence-backed comparisons and necessary negative facts when they clarify an important distinction. The rule targets rhetorical filler, not accuracy.
- Revise sentences that exist primarily to contrast something with an unrelated alternative; retain factual qualifications and sourcing.

## Internal links: natural, not announced

- Read the current `coverage-index.json` before drafting; compare the underlying event against existing coverage and link only to genuinely relevant **published** Gamblee articles using their exact indexed URLs.
- Embed links directly into sentences where the referenced facts or event already belong. Use natural, specific anchor text; do not construct extra sentences just to insert links.
- Do **not** introduce links with phrases like "As Gamblee previously reported", "For more context", "Read our coverage", "Related reading", or announce that the article is interlinked.
- No link quota or default target count. Zero internal links is preferable to forced or tangential links. Avoid repeated links to the same destination.
- Link external primary evidence just as naturally, attached to the claims it supports. Do not add a generic source/link dump in place of contextual attribution.
- Verify that linked pages actually correspond to the claim. Treat new material facts in older stories as an update where appropriate, not automatically as a new article.

**Good:** "The regulator's decision follows [earlier restrictions on sports-event contracts](https://www.gamblee.com/articles/ohio-says-it-will-enforce-gambling-laws-against-kalshi/)." (Only when that relationship is sourced and relevant.)

**Avoid:** "For more context, see Gamblee's previous article about prediction markets."

## Featured images: restrained and credible

- Prefer genuine, relevant editorial or primary-source photography **with verified commercial reuse rights**. Credit the rights holder and retain source-page information as required by the image type and contract.
- If no suitable reusable real image exists, use one bespoke generated image with a **single clear subject**, simple composition, restrained colour palette, natural lighting and realistic textures. Favor documentary-style restraint over conceptual spectacle.
- Avoid multi-panel collages, split-screen composites, infographics disguised as photographs, crowded arrangements, unnatural glow, dramatic cyberpunk effects, floating symbols, fabricated official documents, synthetic screenshots/interfaces, and made-up logos or legible text.
- Avoid the default visual formula of a laptop + poker chips + flag + charts. Do not reuse the same subject, angle, palette or composition across consecutive stories. Rotate responsibly among real locations, architecture, appropriate objects and genuine licensed portraits.
- A photograph of the real subject is preferable to a fabricated depiction of a named person or real-world allegation. For unresolved allegations, use neutral illustrative imagery; never visually imply guilt.
- Keep a clean, readable thumbnail crop. One separate image per Article. Do not combine different stories into a collage or rely on an unrelated image merely to fill the slot.
- If an appropriate image cannot be verified or created, use `featured_image.type=none` instead of supplying a misleading image.

## Pre-delivery review

1. Re-read the live GitHub authoring contract, vocabulary index, both complete canonical subjects and entities lists (verify item counts), and the other applicable canonical vocabularies.
2. Check current published coverage for duplicate events and meaningful updates; acknowledge that unpublished drafts are not indexed.
3. Verify consequential facts and dates against sources; maintain allegations/proposals/decisions distinctions. Review the story's depth against its significance and check that readers get material context, consequences and remaining uncertainties without filler. For major stories, complete the applicable research checks above or record the limitations.
4. Read all internal and external links in context: relevant destination, unobtrusive anchor, no contrived linking sentences. Check for reachable originating evidence, correct and sufficient attribution, unnecessary competitor links or duplicate sources, and genuinely relevant published internal links.
5. Inspect the featured image: rights/credit where applicable, credible minimal composition, distinct from recent images, accurate alt text.
6. Validate the complete `article.json` against the current schema and check ZIP root contents/image filename. Never publish directly.

When this guide and the machine authoring contract conflict on file structure, fields, or canonical values, follow the machine contract.

## Required subject and entity classification

Before authoring, consult the latest canonical subjects and entities vocabularies. Include every directly relevant existing subject and entity slug in context.subjects and context.entities. Search both vocabularies even for general news; Article Tags and topics are not substitutes. Empty arrays are valid only when lookup finds no directly relevant canonical term. Never invent terms or attach incidental or generic classifications merely to fill a field.

Use [canonical subjects](vocabulary/subjects.json) and [canonical entities](vocabulary/entities.json). Review the classifications before delivery so articles can appear on the corresponding comparison pages.

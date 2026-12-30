# X and YouTube in articles

Use an embed when the reader benefits from a person’s exact words or from seeing an event unfold. Keep the essential fact, context and attribution in the article. A post confirms what its author said. Establish the underlying claim independently.

## Check the destination first

Open the [active contract](authoring-contract.json). Only supply `embeds` if the destination accepts schema 1.3 and exposes `schema.properties.embeds`. If this snapshot is stale, check the [public importer contract](https://www.gamblee.com/wp-json/gamblee-core/v1/articles/authoring-contract). For a 1.1 or 1.2 importer, use ordinary descriptive links and omit both the field and the markers. The [versioned release contract](contracts/authoring-contract-v1.3.json) is available for testing before installation.

## Preparation

1. Confirm the original account or channel, date, exact URL, context and availability. For a clip check the relevant segment, audio and actions. Check for an edit, later qualification or correction. Use the original public source where possible. Skip copied clips, promotional calls to action and posts that only repeat the article.
2. Set `schema_version` to `"1.3"`. Add up to three objects in the optional root `embeds` array. Use each original only once. Set a unique short ID starting with a lowercase ASCII letter, followed by lowercase letters, digits or single hyphens, up to 48 characters.
3. Insert exactly one plain top-level paragraph such as `<p>{{embed:organiser-post}}</p>` per ID. Place it next to the relevant passage. Use separate paragraphs for [data visuals](article-visuals.md). Do not nest a marker in a list, quotation, heading or other element.
4. Keep the normal ZIP layout with one `article.json` and at most one local featured image. Exclude video files, player markup, scripts, shortcodes, copied platform HTML, embeds from other services, custom CSS, remote thumbnails and bare URL paragraphs. Use ordinary anchors for other citations.
5. Check every visible name, excerpt, title, caption and label against the complete subject and entity vocabularies. A platform used only to host a clip need not be a subject of the story. Reopen the ZIP and check all fields and marker positions against the active importer.

The [example fragment](examples/article-embeds.json) contains fictitious placeholders for testing the two shapes. Replace every placeholder with verified material. It is not a complete article.

## X

Set `type` to `x` and use the canonical `https://x.com/HANDLE/status/NUMERIC_ID` URL. Remove tracking parameters. Include the display name in `author` (up to 100 characters), a short, faithful `excerpt` (up to 280 characters) and the original `published_at` timestamp with seconds and a UTC offset or Z. Mark omissions without changing meaning. The handle comes from the URL. The time displays in Eastern time.

Check whether the speaker is making a claim or announcing a decision. Give any material clarification comparable prominence in the prose. The local excerpt and source link remain readable if X is unavailable.

## YouTube

Set `type` to `youtube`. Use `https://www.youtube.com/watch?v=VIDEO_ID` for standard playback or `https://www.youtube.com/shorts/VIDEO_ID` for a portrait Short. The ID has 11 characters. Give a clear editorial `title` (up to 160 characters), the original `channel` (up to 100), the video publication date in `published_on` (YYYY-MM-DD) and optionally a verified `location` (up to 100).

The cover uses the local featured image where available. Only use `poster_rotate: true` for a Short with suitable landscape artwork. Check the crop on a phone. Keep portraits, signage, text and photos upright. Do not describe an illustration as a frame from the video.

For a verified sequence of three scores, add `scores` with exactly three objects in order. Each has a short text `value` of up to four characters and a text `label` of up to sixteen. Omit scores for unrelated footage. Avoid repeating the same breakdown in a separate chart.

## Preview and privacy

The importer validates and previews local content before creating a draft. It never needs a social login or a third-party player to validate a ZIP. After permission and a reader action, the public article can display the original post or video. When permission is unavailable or refused, the direct link, quote and other editorial context remain available. No author-supplied consent logic is accepted.

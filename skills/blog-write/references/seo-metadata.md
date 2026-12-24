# SEO Metadata Authoring Contract


Treat metadata as a publication deliverable, not an afterthought. Draft it from the approved outline and final article, then run a consistency pass after the body is complete. The eight requested metadata fields are distinct: never copy one string into every field merely to fill the schema.

```yaml
---
title: "[Clear article/H1 title, aligned with the primary search intent]"
description: "[META DESCRIPTION: unique search snippet, usually 140-160 characters; lead with the reader outcome and accurately represent the article]"
excerpt: "[EXCERPT: 1-2 sentence editorial summary, usually 30-55 words; explain the subject, audience/value and useful scope without repeating the meta description verbatim]"
lsi_focus_tags:
  - "[semantic subtopic/entity]"
  - "[related concept]"
  - "[reader-intent variant]"
keywords_legacy: "[Optional comma-separated legacy CMS keywords; preserve only when the publishing workflow needs them]"
og_title: "[OG TITLE: social-share headline, typically close to the article title but optimized for a compelling, accurate link preview]"
og_description: "[OG DESCRIPTION: social preview copy, usually 1-2 concise sentences; emphasize why the page is worth opening, without clickbait]"
twitter_title: "[TWITTER TITLE: concise X/Twitter card headline, ideally under 70 characters]"
twitter_description: "[TWITTER DESCRIPTION: standalone card copy, ideally under 200 characters]"
date: "YYYY-MM-DD"
author: "[Author name]"
canonical: "[https://site.example/blog/post-slug/, final public URL]"
slug: "[post-slug, optional; if set, name the file <slug>.md]"
site_name: "[Site name, optional; derived from canonical host]"
lang: "en"
og_image_alt: "[Descriptive sentence about the actual hero image]"
tags: ["[editorial category]", "[topic tag]"]
lastUpdated: "YYYY-MM-DD"
---
```

**Field-by-field editorial rules**

1. **`description` / META DESCRIPTION**: Write for the search-result snippet, not as a teaser. State what the page answers, include the primary topic naturally, and make the benefit concrete. Aim for roughly 140-160 characters as an editorial target, but never pad, truncate awkwardly, or sacrifice accuracy to hit a count. Google may generate a different snippet. No keyword lists, unverifiable superlatives, or claims the body does not substantiate.
2. **`excerpt` / SHORT SUMMARY**: Write a human-facing summary for archive cards, newsletters, CMS previews, and feeds. Usually 30-55 words. It can provide more context than the meta description, should read naturally as standalone editorial copy, and must not introduce facts absent from the article. Do not treat it as a second meta description.
3. **`lsi_focus_tags`**: Use a short, curated list (normally 5-8) of genuinely relevant entities, subtopics, synonyms, adjacent concepts, and specific long-tail concepts supported by the article. Think semantic coverage, not a quota. Do not call these official Google LSI keywords, do not stuff exact-match variants, and omit concepts that the article does not meaningfully cover. Prefer a YAML list.
4. **`keywords_legacy`**: Compatibility-only field for older CMS/import pipelines. Use only if the destination needs a comma-separated legacy keyword string. It is not a Google ranking field and must not be emitted as a `meta keywords` tag. Avoid duplicating the entire tag list here.
5. **`og_title`**: Open Graph title for link previews (Facebook, LinkedIn, messaging apps). Keep it accurate and recognizable; it may differ from the SEO title when a social-first framing improves clarity. Do not use bait, false urgency, or a promise the article does not fulfill.
6. **`og_description`**: Social preview description. Lead with the strongest reader-relevant angle, make the value clear, and ensure it remains faithful to the article. It may be warmer or more benefit-led than the search description, but should not be a verbatim duplicate by default.
7. **`twitter_title`**: A compact, scan-friendly X/Twitter card headline. Aim below 70 characters where practical; retain the core subject and avoid hashtags or emoji unless the publication voice specifically calls for them.
8. **`twitter_description`**: A compact, self-contained card description. Aim below 200 characters; prioritize the article's concrete value, avoid repeating the title, and do not append engagement bait.

**Metadata workflow and precedence**

- Establish the primary keyword, search intent, audience, and one-sentence article promise before drafting metadata. Use the approved research/brief; do not invent keyword metrics or search volume.
- Draft the excerpt and social variants only after the article body is stable. The meta description can be drafted earlier, but must be re-checked against the finished article.
- Distinguish the fields: `description` powers the search snippet and remains the required renderer field; `og_title` / `og_description` override social preview values; `twitter_title` / `twitter_description` independently override X card values. If optional social fields are absent, renderer fallbacks use `title` and `description`.
- `lsi_focus_tags` supplements editorial `tags`; it does not replace categories or the primary keyword. Use it as a semantic coverage checklist when reviewing headings and body, not as a requirement to insert every phrase.
- Keep `keywords_legacy` only for backward compatibility. Never create a `meta name="keywords"` tag.
- Re-read every metadata claim against the final visible article. No unsupported numbers, dates, guarantees, pricing, first-hand experience, or outcome claims.
- If a project CMS has its own field names, preserve these canonical keys in the draft and map them in the platform export; do not silently rename or drop them.

`title`, `description`, `date` and `author` are required by the renderer. `canonical`
is required in practice: Gate 5 checks it and relative image URLs resolve against
it. The orchestrator fills it from the project's site URL (the `BRAND.md` site URL,
loaded through the fenced helper) plus the post path, or asks the user once and
reuses the answer; never leave it empty. The markdown file stem is the artifact
stem (`S.html`, `S.pdf`) unless `slug` is set, and Gate 2 needs the `.md`, `.html`
and `.pdf` to share one name, so when you set `slug` name the file `<slug>.md`.
Use a lowercase slug-style file name. The full key list and what consumes each key is the "Required frontmatter"
table in `${CLAUDE_SKILL_DIR}/../blog/references/blog-delivery-contract.md`.
The hero is the `hero.<ext>` file in the draft folder, not a frontmatter key.

If the publishing platform needs extra fields (for example `coverImage`,
`ogImage`, `image`, `hero`, `thumbnail`), add them for the platform copy; the
renderer ignores keys it does not read.


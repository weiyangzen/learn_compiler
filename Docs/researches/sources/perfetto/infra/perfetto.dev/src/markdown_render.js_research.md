# Research: sources/perfetto/infra/perfetto.dev/src/markdown_render.js

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/markdown_render.js`
- Purpose: render markdown into site HTML with Perfetto-specific link rules, syntax highlighting, callouts, tabs, image copying, and dead-link checks.
- Important symbols: `hrefInDocs()` normalizes doc-relative links; `assertNoDeadLink()` validates local targets except `.autogen`; `renderHeading()` adds anchors and page title; `renderLink()` rewrites `/docs/...` links and `/src`/repo-root paths to Chromium Source; `renderCode()` handles Mermaid vs highlighted code; `renderListItem()` hoists trailing `{.tag-*}` annotations onto `<li>` classes; `renderHtml()` implements custom `<?tabs>` blocks.
- Dependencies: `ejs`, `marked`, `fs-extra`, `highlight.js`, `yargs`, Node `path`.
- Integration role: core site renderer shared by docs pages and nav generation; feeds EJS templates and copies referenced images into output.
- Risks: `curDocDir` is assigned without declaration, creating a global; tab rendering wraps rendered HTML inside `<p>` tags, which can nest block content oddly; link policy forbids `../` and will hard-fail the build.
- Study notes: source links are validated locally before being redirected to Chromium Source, so repo-relative docs can reference code paths safely.

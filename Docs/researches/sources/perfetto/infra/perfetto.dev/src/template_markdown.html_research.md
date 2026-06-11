# Research: sources/perfetto/infra/perfetto.dev/src/template_markdown.html

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/template_markdown.html`
- Purpose: docs-page EJS template.
- Important structure: three-part `.docs` layout with `<nav class="nav">`, `<main class="doc" data-md-file=...>`, and empty `<section class="toc">` populated by JS.
- Dependencies: EJS locals `nav`, `markdown`, `fileName`; shared header/footer partials.
- Integration role: host template for `markdown_render.js` output and sidebar nav HTML.
- Risks: nav HTML is injected raw; TOC depends entirely on client-side generation.

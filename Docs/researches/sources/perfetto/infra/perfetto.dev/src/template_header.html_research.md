# Research: sources/perfetto/infra/perfetto.dev/src/template_header.html

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/template_header.html`
- Purpose: shared HTML `<head>` and top navigation partial.
- Important configuration: sets canonical URL from `fileName`, loads Google fonts/icons, includes `/assets/style.css`, `/assets/tomorrow-night.css`, and `/assets/script.js`; nav varies between homepage and docs pages.
- Dependencies: EJS locals `title`, `fileName`.
- Integration role: establishes the DOM structure expected by `script.js` (`.site-header`, `.menu`, `#search`, nav links).
- Risks: viewport disables user scaling; external font/CDN dependencies are hard-coded; docs/home branching is path-based.
- Study notes: the search container only exists on `/docs/*`, matching JS guards.

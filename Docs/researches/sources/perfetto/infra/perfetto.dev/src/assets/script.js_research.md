# Research: sources/perfetto/infra/perfetto.dev/src/assets/script.js

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/assets/script.js`
- Purpose: client-side behavior for the docs site and homepage: nav filtering, TOC generation/highlighting, Mermaid loading, search UI, tabs, redirects, mobile menu, and a Chinese translation banner.
- Important symbols: `updateNav()` builds audience chips from `tag-*` classes and persists state in `sessionStorage`; `updateTOC()` derives right-side TOC from heading anchors; `initMermaid()` lazy-loads `/assets/mermaid.min.js`; `setupSearch()` queries Google Custom Search; `legacyRedirectMap` and `redirectMap` preserve old URLs.
- Dependencies: DOM APIs, `ResizeObserver`, `fetch`, `sessionStorage`/`localStorage`, global `mermaid` after lazy load.
- Integration role: tightly coupled to markdown output and CSS classes from `markdown_render.js`, `template_*.html`, and `style.scss`.
- Risks: Google API key is exposed client-side; search debounce is one-shot rather than reset-on-keypress; no fetch error handling; nav state keys depend on `innerHTML`; redirect logic is client-side only.
- Study notes: current-page visibility overrides audience filtering so the sidebar never hides the active doc; Mermaid runs with `securityLevel: "loose"` to allow in-page links.

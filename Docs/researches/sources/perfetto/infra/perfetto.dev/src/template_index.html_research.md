# Research: sources/perfetto/infra/perfetto.dev/src/template_index.html

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/template_index.html`
- Purpose: homepage EJS template.
- Important structure: hero banner, four highlight tiles, four feature sections, CTA buttons to docs/UI.
- Dependencies: shared header/footer partials and asset images under `/assets`.
- Integration role: landing page counterpart to doc pages; CSS classes map directly to homepage styles in `style.scss`.
- Risks: content and URLs are static; old quickstart URLs in CTAs rely on client-side redirect maps to remain valid.
- Study notes: section ids (`profiling`, `tracing`, `viewer`, `analysis`) back the highlight-anchor links.

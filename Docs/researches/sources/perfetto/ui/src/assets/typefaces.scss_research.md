# Research: sources/perfetto/ui/src/assets/typefaces.scss

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/typefaces.scss`
- Purpose: declares bundled webfonts and icon-font mixins used throughout the UI.
- Important symbols/config: `@font-face` blocks for `Roboto`, `Roboto Condensed`, `Roboto Mono`, and `Material Symbols Sharp`; mixins `icon`, `icon-filled`, and `hidden-while-fonts-loading`.
- Dependencies/integration: asset URLs are relative (`assets/*.woff2`) and therefore depend on bundler/serving-root rewriting; `body.pf-fonts-loading` controls temporary icon visibility suppression.
- Risks/study notes: `Roboto Condensed` points at `Roboto.woff2`, so the condensed face is simulated via `font-stretch` rather than a distinct file; `font-display: block` for material symbols may intentionally hide icons until font load completes.

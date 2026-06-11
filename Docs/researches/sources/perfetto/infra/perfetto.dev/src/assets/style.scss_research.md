# Research: sources/perfetto/infra/perfetto.dev/src/assets/style.scss

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/assets/style.scss`
- Purpose: primary stylesheet for homepage and docs pages.
- Important configuration: root CSS variables define colors/layout/animation gates; `.docs` uses a three-column grid (`nav`, `doc`, `toc`); `.audience-filter`, `.compressible`, `.tab-box`, `.callout`, `.cn-docs-banner` map directly to JS-generated markup/classes.
- Dependencies: Sass nesting/mixins, Google fonts declared in templates, JS-set `--anim-enabled`.
- Integration role: visual contract for `script.js` behaviors and EJS/markdown-generated structure.
- Risks: behavior depends on exact class names and DOM depth; many transitions assume JS sets classes like `expanded`, `compressed`, `selected`; mobile nav behavior is partly hidden until JS toggles `after_first_click`.
- Study notes: TOC/nav responsiveness is controlled entirely in CSS once JS has generated anchors and classes; docs pages restyle footer separately from homepage.

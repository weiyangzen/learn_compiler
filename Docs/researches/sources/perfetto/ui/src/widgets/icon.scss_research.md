# Research: sources/perfetto/ui/src/widgets/icon.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/icon.scss`
- Purpose: icon-font styling layer for material-style icon glyphs with optional filled and intent variants.
- Key symbols/config: `@layer pf-widgets`, `.pf-icon`, `.pf-filled`, and intent classes mapped from `common.ts`.
- Dependencies/integration: depends on imported typeface/theme mixins like `icon`, `icon-filled`, and `hidden-while-fonts-loading`.
- Risks/study: this is font-based icon rendering, so availability/loading of the font face directly affects UI correctness.

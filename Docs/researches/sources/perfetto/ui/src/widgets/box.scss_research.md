# Research: sources/perfetto/ui/src/widgets/box.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/box.scss`
- Purpose: spacing/fill-height CSS for a generic box container.
- Key symbols/config: base `.pf-box` padding is `4px`; modifier classes `pf-box--fill-height` and `pf-spacing-{none,small,medium,large}` adjust height/overflow or padding.
- Dependencies/integration: intended for `Box` in `box.ts` and `classForSpacing()` values from `common.ts`.
- Risks/study: spacing is hardcoded in pixels, so token changes require editing both SCSS and TS spacing mapping.

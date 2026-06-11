# Research: sources/perfetto/ui/src/widgets/callout.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/callout.scss`
- Purpose: callout/banner styling with intent-based tinting and optional icon slot.
- Key symbols/config: nested `color-theme` mixin, `.pf-callout__content`, intent classes using `classForIntent` outputs, and border/background derived from `currentColor`.
- Dependencies/integration: imported by `Callout`; depends on theme variables and border radius.
- Risks/study: using `currentColor` for border tint means text/icon color choice directly affects border contrast.

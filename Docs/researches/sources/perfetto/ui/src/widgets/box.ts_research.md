# Research: sources/perfetto/ui/src/widgets/box.ts

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/box.ts`
- Purpose: generic padded container component with standardized spacing classes.
- Key symbols: `BoxAttrs` extends `HTMLAttrs` with `fillHeight` and `spacing`; `Box.view()` combines caller classes with `pf-box--fill-height` and `classForSpacing(spacing)`.
- Dependencies/integration: depends on `classNames`, `classForSpacing`, and `box.scss`.
- Risks/study: defaults to `spacing='medium'`; component is purely presentational and forwards arbitrary attrs to the root.

# Research: sources/perfetto/ui/src/widgets/anchor.scss

Source group: `group-007607-8aa18a098c20`
Grouped report: `Docs/researches/groups/group-007607-8aa18a098c20_research.md`

## `sources/perfetto/ui/src/widgets/anchor.scss`
- Purpose: theme styling for `.pf-anchor` links and optional start/end icons.
- Key symbols/config: imports `../assets/theme`; uses `$border-radius`, `color_hover(transparent)`, and `focus` mixin; hover thickens underline and adds background.
- Dependencies/integration: class names must match `Anchor`/`linkify` output in `anchor.ts`.
- Risks/study: visual affordances depend on theme CSS variables like `--pf-color-primary`; icon spacing is only 1px, so alignment is tightly coupled to icon font metrics.

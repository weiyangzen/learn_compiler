# Research: sources/perfetto/ui/src/widgets/text_input.scss

Source group: `group-007608-66f5bfaa5bff`
Grouped report: `Docs/researches/groups/group-007608-66f5bfaa5bff_research.md`

## `sources/perfetto/ui/src/widgets/text_input.scss`
- Purpose: themed text-input wrapper with optional left icon.
- Key styling: inline-flex wrapper, focused/disabled border states via `:has()`, flexible inner input with native styles removed.
- Integration: class contract used by `text_input.ts`.
- Risks/study notes: relies on CSS `:has()`, which is modern-browser dependent; disabled appearance is attached to child input presence.

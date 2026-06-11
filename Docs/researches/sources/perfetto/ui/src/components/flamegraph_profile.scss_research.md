# Research: sources/perfetto/ui/src/components/flamegraph_profile.scss

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/flamegraph_profile.scss`
- Purpose: styles the flamegraph profile container and a `.selected` text area.
- Important symbols/configuration: `.pf-flamegraph-profile` uses `position: relative` specifically so absolutely positioned local modal dialogs anchor correctly.
- Dependencies/integration: meant to wrap other flamegraph content rather than define behavior.
- Risks/study notes: no logic; purely layout/styling.

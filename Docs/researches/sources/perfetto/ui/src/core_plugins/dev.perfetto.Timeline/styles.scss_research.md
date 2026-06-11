# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/styles.scss

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/styles.scss`
- Purpose: aggregate stylesheet entrypoint for the timeline plugin.
- Important symbols/config: imports `timeline_page.scss`, `timeline_toolbar.scss`, and `minimap.scss`.
- Dependencies/integration: pulled by the plugin entrypoint so all timeline-related styles are bundled together.
- Risks/study notes: no logic; its role is bundling order.

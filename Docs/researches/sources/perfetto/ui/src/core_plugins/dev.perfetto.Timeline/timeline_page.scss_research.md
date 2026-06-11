# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_page.scss

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/timeline_page.scss`
- Purpose: main layout/styling for the timeline page, header, pinned-track area, scrolling track tree, toolbar, and some auxiliary widgets.
- Important symbols/config: `.pf-timeline-page` flex layout, `__timeline`, `__overview`, `__header`, `__pinned-track-tree`, `__scrolling-track-tree`, toolbar width using `--track-shell-width`, and small styles for tooltips/filter UI.
- Dependencies/integration: consumed by the plugin entrypoint; layout matches DOM structure in `index.ts`, `track_tree_view.ts`, and `timeline_toolbar.ts`.
- Risks/study notes: header uses a pseudo-element with scroll gutter to align with scrolling content. Several stacking/isolation rules exist to keep high-z overlays contained.

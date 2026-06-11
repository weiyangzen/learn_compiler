# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/styles.scss

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/styles.scss`
Purpose: styles the sched-slice latency visualization embedded in the details panel. Important symbols/config: `.pf-sched-latency` and its `__background`, `__wakeup-text`, `__latency-text`, and `__explanation` elements. Dependencies/integration: tightly coupled to the SVG/text layout emitted by `SchedSliceDetailsPanel.renderSchedLatencyInfo()`. Risks/study notes: uses fixed absolute positioning, so layout flexibility is limited.

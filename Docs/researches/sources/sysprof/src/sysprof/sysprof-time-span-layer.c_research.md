# Research: sources/sysprof/src/sysprof/sysprof-time-span-layer.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-span-layer.c`
Purpose: Chart layer that renders time spans as horizontal bars and instantaneous events as diamond markers, with optional per-label auto-coloring.
Important symbols/configuration: Holds `axis`, `series`, two `SysprofNormalizedSeries` (`normal_x`, `normal_x2`), a `GBindingGroup` that binds series expressions into those normalized series, `colors_hash` for label-to-color assignment, and configurable `color`/`event_color`; `lookup_item()` reverse-maps pointer coordinates to source items.
Dependencies/integration: Depends on normalized-series infrastructure, `SysprofTimeSeries` labels, chart-layer accent colors, and Adwaita dark-mode detection.
Risks/study notes: `set_event_color()` mistakenly updates `self->color_set` instead of `self->event_color_set`, so custom event-color state tracking looks wrong; auto-color hash grows per distinct label; rendering assumes normalized x arrays are aligned by index.

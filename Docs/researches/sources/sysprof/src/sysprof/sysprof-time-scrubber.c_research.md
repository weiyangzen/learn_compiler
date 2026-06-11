# Research: sources/sysprof/src/sysprof/sysprof-time-scrubber.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-time-scrubber.c`
Purpose: Interactive timeline container that hosts charts, shows hover readouts, supports drag selection, and triggers zoom to selection.
Important symbols/configuration: Template children include `ruler`, `timecode`, `informative`, `zoom`, `vbox`; pointer motion drives `set_motion()`, which updates timecode and uses `sysprof_chart_layer_lookup_item()` plus `_sysprof_session_describe()` for contextual text; drag gestures select a time span mapped from x-range; custom `GtkBuildable` handler accepts `<child type="chart">`.
Dependencies/integration: Sits above session state, time ruler, chart layers, and descriptive session helpers; visibility of zoom button tracks whether selected and visible ranges differ.
Risks/study notes: `gtk_widget_compute_point()` logic in `set_motion()` appears inverted (`if (!compute_point) { ... lookup_item ... }`), so informative hover text may be gated incorrectly; selection math assumes charts begin at x=0.

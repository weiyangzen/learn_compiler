# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/display_metrics.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/display_metrics.py`
Purpose: synthetic trace for display refresh-rate switching and `DisplayPowerController#updatePowerState` runtime. Important symbols: `panel_fps` print counters, duplicate 120/24 entries, and two `track_event_slice` calls named `DisplayPowerController#updatePowerState`. Dependencies/integration: used by `display_metrics` metric to compute refresh-rate switch counts/stats and update-power-state averages. Risks/study notes: comments document intended duplicate-handling semantics; timestamps are spaced in ns-like units but outputs are reported in ms/microseconds, so unit conversion matters.

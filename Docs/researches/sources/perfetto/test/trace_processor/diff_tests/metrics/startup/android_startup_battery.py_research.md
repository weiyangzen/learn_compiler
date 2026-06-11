# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_battery.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/startup/android_startup_battery.py`
Purpose: synthetic battery-counter trace for battery metric output. Important symbols: `add_battery_counters` and `add_battery_counters_no_curr_ua`, with charge, capacity, current, avg current, and voltage values over four timestamps. Dependencies/integration: feeds `android_batt`. Risks/study notes: one sample intentionally omits instantaneous current, so metric code must tolerate partial battery samples when computing aggregates.

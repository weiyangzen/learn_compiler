# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/composition_layer.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/composition_layer.py`
Purpose: synthetic counter trace for total HWC layer counts per display. Important symbols: repeated `trace.add_print(... 'C|10|HWComposer: Total Layer for PrimaryDisplay(0)|N')` plus a secondary-display sample. Dependencies/integration: consumed by `android/android_hwcomposer.sql`, which parses print-style counters into `total_layers`. Risks/study notes: repeated zeros and same-timestamp values probe dedup/transition behavior; only visible contract here is counter-string format.

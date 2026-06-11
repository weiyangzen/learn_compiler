# Research: sources/perfetto/src/trace_processor/metrics/sql/android/jank/internal/counters.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/jank/internal/counters.sql`
Matches post-CUJ counters back to the correct CUJ window, avoiding accidental capture from the next CUJ of the same name. The main output is `android_jank_cuj_counter_metrics`, using `_android_jank_cuj_counter_value` and `_android_cuj_missed_vsyncs_for_callback` from included CUJ modules plus heuristics around `ts_earliest_allowed_counter` and `ts_end_next_cuj`. Integration role is to align FrameTracker/statsd-style counters with CUJ records; study note: process-specific exceptions (`com.android.*`, Nexus Launcher) are baked into the time-window heuristic.

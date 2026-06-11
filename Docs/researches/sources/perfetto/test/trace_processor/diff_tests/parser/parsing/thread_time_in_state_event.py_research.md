# Research: sources/perfetto/test/trace_processor/diff_tests/parser/parsing/thread_time_in_state_event.py

Source group: `group-007565-22c47b6d85b7`
Grouped report: `Docs/researches/groups/group-007565-22c47b6d85b7_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/parsing/thread_time_in_state_event.py`
Synthetic process-stats trace for time-in-state aggregation across little/big cores. It sets a fake device fingerprint and CPU frequency tables, then emits `process_stats` packets at 1s intervals with selective counter changes per pid. Integration role is testing derived thread/process time-in-state events and cluster-specific tracks; comments explain intended edge cases like missing packets and unchanged values. Risk: behavior depends on device-profile assumptions (`crosshatch`) and on delta calculation between sparse samples.

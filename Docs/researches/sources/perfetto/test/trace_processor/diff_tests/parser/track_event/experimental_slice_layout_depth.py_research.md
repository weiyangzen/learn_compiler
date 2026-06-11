# Research: sources/perfetto/test/trace_processor/diff_tests/parser/track_event/experimental_slice_layout_depth.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/track_event/experimental_slice_layout_depth.py`
- Purpose: synthetic generator for async slices that start/end at adjacent boundaries, targeting layout-depth behavior.
- Important symbols: three track descriptors and three `add_track_event_slice("AsyncSlice", ts, dur, track=...)` calls with non-overlapping intervals.
- Dependencies/integration: consumed by `track_event/tests.py` through `Path(...)`.
- Risks/study notes: despite bug reference about same-time boundaries, the visible data uses consecutive non-overlapping 10 ms windows; the test outcome relies on the layout algorithm, not parser complexity.

# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/slices/tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/slices/tests.py`
Purpose: validates slice-oriented stdlib modules for contextual views, hierarchy helpers, flattening, CPU attribution, per-slice time-in-state, and self duration. Important symbols include `Slices(TestSuite)`, module entrypoints `slices.with_context`, `slices.hierarchy`, `slices.flat_slices`, `slices.cpu_time`, `slices.time_in_state`, and `slices.self_dur`, plus internal helpers like `_slice_remove_nulls_and_reparent!`. Dependencies are the local synthetic trace generator `trace.py`, real traces like `chrome_input_with_frame_view.pftrace` and `example_android_trace_30s.pb`, and core `slice`/`thread_track`/`thread` tables. Integration role is strong contract coverage for public views (`thread_slice`, `process_slice`, `thread_or_process_slice`) and internal tree-like slice transforms used by higher-level modules. Risks/study notes: hierarchy tests are small and idealized; `_slice_remove_nulls_and_reparent!` is especially important because it encodes structural repair logic when payload columns are nulled.

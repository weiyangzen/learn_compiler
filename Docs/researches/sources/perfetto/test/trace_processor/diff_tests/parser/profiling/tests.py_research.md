# Research: sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests.py`
- Purpose: broad profiling-parser suite spanning smaps, heap graphs, perf samples, annotations, counter followers, and intrinsic perf counter-set tables.
- Important symbols: `Profiling(TestSuite)`, `Metric('profiler_smaps')`, `experimental_flamegraph`, `experimental_annotated_callstack`, `perf_sample`, `perf_counter_track`, and intrinsic tables like `__intrinsic_perf_counter_set`.
- Dependencies/integration: mixes inline textprotos, local textproto fixtures, and binary traces to validate parser output against both user-facing and intrinsic schema.
- Risks/study notes: several tests are regression-focused (`heap_graph_huge_size`, empty callstack, follower counters); good reference for perf-sample clock/counter modeling and annotation taxonomy (`aot`, `interp`, `common-frame-interp`).

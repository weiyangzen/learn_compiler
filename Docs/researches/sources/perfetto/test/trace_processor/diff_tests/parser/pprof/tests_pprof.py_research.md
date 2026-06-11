# Research: sources/perfetto/test/trace_processor/diff_tests/parser/pprof/tests_pprof.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/pprof/tests_pprof.py`
- Purpose: diff-test coverage for pprof ingestion into Perfetto aggregate profile tables and stack-profile tables.
- Important symbols: `PprofParser(TestSuite)` with tests for single-metric CPU, multi-metric pprof, sample counting, flamegraph frame/value extraction, and `stack_profile_mapping` joins.
- Dependencies/integration: uses `DataPath(...pprof)` fixtures plus `DiffTestBlueprint`, querying `__intrinsic_aggregate_profile`, `__intrinsic_aggregate_sample`, `stack_profile_callsite/frame/mapping`.
- Risks/study notes: asserts exact floating-point totals and row ordering; good map of the SQL surface expected from the pprof parser, especially profile/sample separation by `sample_type_type`.

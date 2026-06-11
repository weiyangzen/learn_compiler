# Research: sources/perfetto/test/trace_processor/diff_tests/parser/profiling/deobfuscation_tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/deobfuscation_tests.py`
- Purpose: targeted tests for Java deobfuscation in profile parsing.
- Important symbols: `Deobfuscation(TestSuite)` with fallback-to-default-package behavior and deobfuscated symbol count for a zipped perf-data fixture.
- Dependencies/integration: queries `stack_profile_frame.deobfuscated_name`; uses both synthetic textproto and archived trace data.
- Risks/study notes: validates package inference fallback when mapping paths are not enough; count-based assertion is coarse but useful for regression detection.

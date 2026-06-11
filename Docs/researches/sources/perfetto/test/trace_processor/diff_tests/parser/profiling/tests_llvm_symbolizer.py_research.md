# Research: sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests_llvm_symbolizer.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests_llvm_symbolizer.py`
- Purpose: validates offline LLVM-based symbolization and flamegraph generation from symbolized samples.
- Important symbols: `ProfilingLlvmSymbolizer(TestSuite)`, `stack_profile_symbol`, `experimental_flamegraph('perf', ...)`, stats counter `symbolization_tmp_build_id_not_found`.
- Dependencies/integration: depends on external-style trace assets with symbol data, but assertions stay at SQL layer.
- Risks/study notes: line/source fields are mostly null in shown outputs, so the key contract is symbol presence and tree shape rather than source attribution.

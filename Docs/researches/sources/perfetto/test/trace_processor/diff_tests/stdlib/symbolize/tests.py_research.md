# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/symbolize/tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/symbolize/tests.py`
Purpose: validates `callstacks.symbolize` integration with symbolizer-backed lookup, including ETM-derived instruction streams. Important symbols are `_callstack_frame_symbolize!(...)`, module dependencies `llvm_symbolizer` and `etm`, `register_files_dir`, and three query styles: direct ETM helper, manual ETM subquery, and static `VALUES`-backed addresses. Dependencies include `simpleperf/cs_etm_u.perf`, symbolizer binaries under `simpleperf/bin`, ETM-specific intrinsics, ELF/file tables, and the `llvm_symbolizer` module. Integration role is end-to-end ABI/tooling coverage for line-level source mapping from addresses to functions/files. Risks/study notes: these are environment-sensitive by design; `<invalid>` rows prove the API must degrade gracefully when an address cannot be symbolized.

# Research: sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests_heap_profiling.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/tests_heap_profiling.py`
- Purpose: heap-profile parser tests, especially deobfuscation, JIT naming, and dump-max semantics.
- Important symbols: `ProfilingHeapProfiling(TestSuite)`, reuse of `heap_profile_deobfuscate_test.sql`, and checks over `heap_profile_allocation`.
- Dependencies/integration: exercises textproto fixtures representing heapprofd dump variants.
- Risks/study notes: `dump_max_legacy` vs `dump_max` encode behavior differences in allocation counts; concise but important for backwards compatibility.

# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/android/heap_profile_tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/android/heap_profile_tests.py`
- Purpose: stdlib test for heap-profile summary-tree output.
- Important symbols: `HeapProfile(TestSuite)`, module `android.memory.heap_profile.summary_tree`, query of `android_heap_profile_summary_tree`.
- Dependencies/integration: consumes `system-server-native-profile` fixture and validates summarized self/cumulative allocation sizes.
- Risks/study notes: compact but important bridge from raw heap-profile callstacks to human-readable aggregation output.

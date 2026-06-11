# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_profile/BUILD.gn

Source group: `group-007524-dd282219ae22`
Grouped report: `Docs/researches/groups/group-007524-dd282219ae22_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/android/memory/heap_profile/BUILD.gn`
Purpose: declares the `heap_profile` SQL source set. Key configuration: sources are `callstacks.sql` and `summary_tree.sql`. Integration role: packages heapprofd/native heap profile analysis separately from Java heap-graph logic. Risks/study: minimal file, but it marks the native-profile surface area exported under `android.memory`.

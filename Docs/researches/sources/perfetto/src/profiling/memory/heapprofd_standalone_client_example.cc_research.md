# Research: sources/perfetto/src/profiling/memory/heapprofd_standalone_client_example.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/heapprofd_standalone_client_example.cc`
- Purpose: minimal example program showing how a custom allocator-like source can report allocations to heapprofd using the public API.
- Important symbols: registers heap `"test"` once, repeatedly calls `AHeapProfile_reportAllocation` from `OtherFn`, then sleeps.
- Dependencies: only `perfetto/heap_profile.h` and `unistd.h`.
- Integration role: demonstrates external consumer usage of the API without exposing any internal session/bootstrap details.
- Risks: example never reports frees, so profiles will show continuously retained allocations; it also uses a very generic heap name.
- Study notes: good for understanding the smallest possible reporting loop, but not representative of realistic balanced alloc/free instrumentation.

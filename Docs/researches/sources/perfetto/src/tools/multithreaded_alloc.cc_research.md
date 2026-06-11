# Research: sources/perfetto/src/tools/multithreaded_alloc.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/tools/multithreaded_alloc.cc`
Purpose: heapprofd client benchmark that emits allocation/free events from multiple threads after profiling is enabled. Important symbols are global heap registration via `AHeapProfile_registerHeap`, `EnabledCallback`, `ScrambleAllocId`, and `Thread`; integration role is stressing sampling/profiling pipelines with deterministic synthetic traffic; risks/study notes: startup blocks until enable callback fires, thread ids are packed into 24 bits, and freeing starts only after `alloc_id > pending_allocs`, leaving one extra outstanding allocation.

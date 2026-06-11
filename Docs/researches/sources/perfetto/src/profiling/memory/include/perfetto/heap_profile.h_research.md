# Research: sources/perfetto/src/profiling/memory/include/perfetto/heap_profile.h

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/include/perfetto/heap_profile.h`
- Purpose: public C API for registering heaps and reporting allocations/frees so heapprofd can attribute them to callstacks.
- Important symbols/config: `HEAPPROFD_HEAP_NAME_SZ = 64`; opaque `AHeapInfo` and callback info structs; `AHeapInfo_create`, callback setters, `AHeapProfile_registerHeap`, `AHeapProfile_reportAllocation`, `AHeapProfile_reportSample`, `AHeapProfile_reportFree`.
- Dependencies: plain C ABI with nullability macros and `extern "C"` support.
- Integration role: this is the stable library-facing surface consumed by custom allocators and instrumentation code; all internals in this group ultimately exist to serve this API.
- Risks: callers must keep allocation IDs unique per live allocation; `reportSample` bypasses built-in sampling and is easy to misuse; heap-name uniqueness is advisory only and left to callers.
- Study notes: comments clearly distinguish “heap” as allocator identity, not memory region, and recommend domain-qualified heap names such as `"dev.perfetto.largeobjects"`.

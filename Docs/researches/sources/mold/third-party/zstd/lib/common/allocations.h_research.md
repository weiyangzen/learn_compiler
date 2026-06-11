# Research: sources/mold/third-party/zstd/lib/common/allocations.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/allocations.h`
- Purpose/role: internal allocation shim around `ZSTD_customMem`, providing `ZSTD_customMalloc()`, `ZSTD_customCalloc()`, and `ZSTD_customFree()`. It bridges public custom allocator hooks from `zstd.h` to internal code using either user-provided callbacks or default `ZSTD_malloc` / `ZSTD_calloc` / `ZSTD_free`.
- Risks/study notes: `ZSTD_customCalloc()` implements zeroing manually when only `customAlloc` exists, assuming the returned pointer is writable and not null before `ZSTD_memset()`. This header is central when tracing workspace ownership and allocator propagation through multithreaded or dictionary-building code.

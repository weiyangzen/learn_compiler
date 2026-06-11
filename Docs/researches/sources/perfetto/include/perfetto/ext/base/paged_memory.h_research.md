# Research: sources/perfetto/include/perfetto/ext/base/paged_memory.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/paged_memory.h`
Purpose: RAII wrapper for page-aligned virtual memory allocation/commit management. Important symbols/config: `PagedMemory::Allocate`, `AdviseDontNeed`, `EnsureCommitted`, `AllocationFlags` (`kMayFail`, `kDontCommit`), and build-time `TRACK_COMMITTED_SIZE()` toggling commit accounting on Windows/ASAN. Dependencies/integration: tied to OS page semantics and container annotations. Risks/study: `EnsureCommitted` is a no-op on some builds, size tracks requested bytes not full reservation size, and callers must respect commit-vs-reserve behavior.

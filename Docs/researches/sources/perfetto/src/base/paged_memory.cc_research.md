# Research: sources/perfetto/src/base/paged_memory.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/paged_memory.cc`
- Purpose: page-aligned guarded allocation wrapper with optional lazy commit tracking and advisory discard.
- Important symbols: `PagedMemory::Allocate`, move operations, destructor, `AdviseDontNeed`, `EnsureCommitted`; helpers `RoundUpToSysPageSize`, `GuardSize`.
- Dependencies: OS virtual memory APIs (`mmap/mprotect/munmap` or `VirtualAlloc/VirtualFree`), sanitizer/container annotations, build flags, logging checks.
- Integration role: used by components needing large bounded buffers with guard pages, e.g. HTTP receive buffers.
- Risks: guard pages and commit behavior are platform-dependent; Windows path reserves outer region then commits selectively, while non-Windows mostly relies on on-demand paging. Move ctor delegates through assignment in an unusual but valid pattern.
- Study notes: allocation returns usable pointer offset one page past base; destructor subtracts guard size to free full region.

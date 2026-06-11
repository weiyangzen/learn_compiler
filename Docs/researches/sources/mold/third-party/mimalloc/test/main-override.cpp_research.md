# Research: sources/mold/third-party/mimalloc/test/main-override.cpp

Source group: `group-007393-4caf029903d1`
Grouped report: `Docs/researches/groups/group-007393-4caf029903d1_research.md`

## `sources/mold/third-party/mimalloc/test/main-override.cpp`
Purpose: C++ override and regression driver covering `new/delete`, STL allocators, cross-thread frees, abandoned-page scenarios, and assorted issue reproductions.

Important symbols/configuration: `various_tests`, `test_mixed1`, and optionally many issue-specific helpers run from `main`; Windows builds can include `<mimalloc-new-delete.h>` and optional DLL test logic; `thread_local MTest tlVariable` probes destruction behavior.

Dependencies/integration: uses public C and C++ mimalloc surfaces (`mi_strdup`, aligned allocators, STL allocator templates, heaps, stats), plus `std::thread`, `std::future`, `std::vector`, and OS sleep primitives.

Risks/study notes: many helpers intentionally stress abandonment and cross-thread free semantics that map directly onto `segment.c`; several issue tests are disabled or platform-guarded, so coverage depends heavily on manual toggling.

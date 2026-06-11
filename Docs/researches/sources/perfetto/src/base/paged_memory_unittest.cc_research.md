# Research: sources/perfetto/src/base/paged_memory_unittest.cc

Source group: `group-007484-1a5c652074d4`
Grouped report: `Docs/researches/groups/group-007484-1a5c652074d4_research.md`

## `sources/perfetto/src/base/paged_memory_unittest.cc`
- Purpose: platform-aware tests for allocation, lazy commit, discard advice, guard pages, and failure-on-OOM path.
- Important symbols: `PagedMemoryTest` cases `Basic`, `SubPageGranularity`, `Uncommitted`, `GuardRegions`, `Unchecked`.
- Dependencies: build flags, VM inspection helpers, death tests, `setrlimit` on supported Unix.
- Integration role: documents intended cross-platform semantics: zero-initialization, page alignment, optional mapping laziness, and crash on guard-region access.
- Risks/coverage gaps: many cases are platform/sanitizer gated, so coverage varies substantially by build.
- Study notes: Linux/Android tests distinguish mapped-vs-resident behavior via `vm_test_utils::IsMapped`.

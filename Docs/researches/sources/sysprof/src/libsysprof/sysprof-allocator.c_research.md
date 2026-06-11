# Research: sources/sysprof/src/libsysprof/sysprof-allocator.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-allocator.c`
- Purpose: page-based bump allocator with string interning table.
- Important symbols/config: `SYSPROF_ALLOCATOR_MIN_PAGE_SIZE` is `4*4096`; small allocations are rounded/aligned; oversized allocations can get dedicated power-of-two pages; `cstring()` deduplicates by hash-table lookup.
- Dependencies/integration: GLib allocation, hash tables, and atomic RC box underpin long-lived analysis structures like callgraphs.
- Risks/study notes: `sysprof_allocator_nextpow2()` hardcodes `64 - __builtin_clzl(...)` and shifts literal `1`, which is portability-sensitive for non-64-bit `gsize`; string dedup fast path depends on stable null-terminated inputs.

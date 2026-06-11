# Research: sources/sysprof/src/libsysprof-capture/tests/allocs-by-size.c

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/tests/allocs-by-size.c`
- Purpose: standalone analysis utility that scans allocation frames and aggregates allocation volume by allocation size.
- Important symbols/configuration: `Item { size, count, cmp }`, `item_compare()`, `allocs_by_size()`, CSV output header `alloc_size,total_alloc,n_allocs`.
- Dependencies/integration: uses GLib containers (`GHashTable`, `GArray`) plus the public reader API from `sysprof-capture.h`.
- Risks/study notes: skipped in Meson tests, so it behaves more like a developer utility than an automated regression test. Sort order is ascending by `cmp`; consumers wanting largest-first must reverse externally.

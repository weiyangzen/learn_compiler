# Research: sources/lttng-ust/src/lib/lttng-ust/rculfhash-mm-mmap.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash-mm-mmap.c`
Purpose: mmap/reservation-based bucket allocator that reserves a large address range and populates/discards subranges lazily. Important symbols: `memory_map`, `memory_populate`, `memory_discard`, backend `lttng_ust_lfht_mm_mmap`; deps: `mmap`, `mprotect`, `munmap`, `getpagesize`, `rculfhash-internal.h`. Integration role: preferred 64-bit backend for bounded table sizes because bucket lookup is direct and allocation can stay sparse; risk/study note: behavior is platform-conditional (`__CYGWIN__` vs overlapping `MAP_FIXED` mappings), so portability and VM semantics are central to understanding failures.

# Research: sources/lttng-ust/src/lib/lttng-ust/rculfhash.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/rculfhash.c`
Purpose: core lock-free, split-ordered, RCU-protected hash table implementation supporting lookup, traversal, add, add-unique, replace, delete, create, and destroy. Important symbols: flag helpers (`REMOVED_FLAG`, `BUCKET_FLAG`, `REMOVAL_OWNER_FLAG`), bit-reversal helpers, `_lttng_ust_lfht_add`, `_lttng_ust_lfht_replace`, `_lttng_ust_lfht_del`, `_lttng_ust_lfht_gc_bucket`, `lttng_ust_lfht_new`, iterator APIs; deps: liburcu pointer/atomic/compiler primitives, pthread mutexes, backend vtables from `rculfhash.h`. Integration role: foundational concurrent container used inside LTTng-UST with explicit RCU read-side requirements and backend-pluggable bucket storage; risk/study note: correctness hinges on pointer low-bit tagging, retry loops, and GC-after-logical-delete, and this port explicitly removed auto-resize/accounting features despite declarations remaining in the public header.

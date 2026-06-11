# Research: sources/lttng-modules/include/lttng/prio_heap.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/prio_heap.h`
Pointer-based max-heap API used by LTTng internals, notably read-side iterator scheduling. The heap stores opaque pointers and uses a caller-provided comparator `gt`.
Important symbols are `lttng_ptr_heap`, `lttng_heap_maximum`, and the external mutation APIs (`init`, `insert`, `remove`, `cherrypick`, `replace_max`). It depends only on kernel allocation flags. Risk areas are ownership/lifetime of pointed-to objects and the O(n) `cherrypick` path, which is explicitly slower than the standard heap operations.

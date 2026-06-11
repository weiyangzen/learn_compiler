# Research: sources/lttng-modules/include/wrapper/list.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/list.h`
RCU/list helper macros derived from older kernel list code. It adds raw-access helpers and safe iteration wrappers for hlist traversal without tracing/debug overhead.
Important symbols are `lttng_hlist_first_rcu`, `lttng_hlist_entry_safe`, `lttng_hlist_for_each_entry`, and `lttng_hlist_for_each_entry_safe`. Integration role is to support lockless traversal in tracing-sensitive contexts.

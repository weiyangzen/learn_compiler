# Research: sources/lttng-modules/include/wrapper/rcu.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/rcu.h`
RCU access/traversal compatibility wrapper. It defines `lttng_rcu_dereference` and lightweight list/hlist iteration macros that avoid extra RCU tracing/debug instrumentation.
Important symbols are `lttng_list_entry_rcu`, `lttng_list_for_each_entry_rcu`, and `lttng_hlist_for_each_entry_rcu`. Integration role is critical in tracing paths where normal RCU helpers may recurse or add noise.

# Research: sources/lttng-ust/src/common/counter/shm.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter/shm.h`
Purpose: internal SHM API and safe pointer-dereference helpers. It declares object-table alloc/append/destroy functions, `lttng_counter_zalloc_shm`, alignment helpers, and macros that validate SHM reference index/offset pairs before producing typed pointers. Integration role is the safe accessor layer above raw shared-memory references. Risk: callers still need correct synchronization; pointer validation prevents bounds abuse, not races.

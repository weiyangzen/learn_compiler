# Research: sources/lttng-ust/src/common/counter/shm_internal.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter/shm_internal.h`
Purpose: core SHM reference representation. `struct lttng_counter_shm_ref` stores volatile object-table index and offset, and `DECLARE_LTTNG_COUNTER_SHMP` provides the tagged union used by typed SHM pointer wrappers. Integration role is compact ABI between shared-memory metadata and typed access macros. Study note: volatility signals cross-process/shared-memory mutation concerns.

# Research: sources/lttng-ust/src/common/counter/counter-types.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter/counter-types.h`
Purpose: private data-model definitions for counters. It defines dimension metadata, per-layout shared-memory state, arithmetic/saturation fields, global sum step unions, and the main `struct lib_counter`. Integration role is the backing ABI between generic counter code and transport wrappers. Study note: `expected_shm`/`received_shm` and `object_table` show that creation can be incremental, especially for daemon/consumer split setups.

# Research: sources/lttng-ust/src/common/counter/shm.c

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter/shm.c`
Purpose: shared-memory object-table implementation for counters. It allocates/mmaps backing storage, zeroes/truncates files, optionally uses NUMA-local allocation policy, appends existing SHM/memory objects, tracks FD ownership, and destroys mappings/FDs safely with the project’s FD tracker. Integration role is the memory-management substrate for the counter subsystem. Risks: mmap/file lifecycle is delicate, `zero_file` and `fsync` impose startup cost, and NUMA behavior is conditional on library/kernel support.

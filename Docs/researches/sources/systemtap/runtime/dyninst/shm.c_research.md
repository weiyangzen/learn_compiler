# Research: sources/systemtap/runtime/dyninst/shm.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/shm.c`
Implements dyninst shared memory creation, connection, growth via `mremap`, linear allocation, finalization, and teardown. It is fundamental infrastructure for all relocatable dyninst shared state. Main risks are allocation-order assumptions, relocation invalidating stale absolute pointers, no per-allocation free, and cleanup coordination across multiple processes.

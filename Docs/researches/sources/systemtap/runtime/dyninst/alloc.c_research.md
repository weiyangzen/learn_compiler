# Research: sources/systemtap/runtime/dyninst/alloc.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/alloc.c`
Maps common allocation APIs onto libc `malloc/calloc/free`, including fake percpu and NUMA helpers. It integrates dyninst runtime with userspace memory management; risks are semantic mismatch versus kernel allocators and the deliberate “uniprocessor/NUMA unaware” simplifications.

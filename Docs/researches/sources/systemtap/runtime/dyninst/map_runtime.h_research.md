# Research: sources/systemtap/runtime/dyninst/map_runtime.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/map_runtime.h`
Implements dyninst map and per-context map allocation/initialization/deletion on shared memory (`_stp_map_new`, `_stp_pmap_new`, `_stp_map_init`, accessors). Dependencies are shared memory allocators, offptr, offset lists, and runtime context counts. Risks are one-big-allocation assumptions, empty `__stp_map_del`, and tight coupling to map node layout/translator-generated structures.

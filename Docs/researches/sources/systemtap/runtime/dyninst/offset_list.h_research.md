# Research: sources/systemtap/runtime/dyninst/offset_list.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/offset_list.h`
Implements doubly-linked and hlist variants using `offptr_t` instead of absolute pointers. This is core infrastructure for shared-memory-safe container structures; risks are the usual list-macro sharp edges plus dependence on correct offptr copying semantics.

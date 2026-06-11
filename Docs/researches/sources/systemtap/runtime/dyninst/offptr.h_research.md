# Research: sources/systemtap/runtime/dyninst/offptr.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/offptr.h`
Defines relative-pointer abstraction `offptr_t` with multiple implementation modes, defaulting to shared-memory-global offsets, plus `DEFINE_OFFPTR_GETSET`. It is critical to dyninst shared-memory relocation safety and underpins lists, stats, globals, and session state. Risks are subtle pointer arithmetic/NULL conventions and strict dependence on `_stp_shm_base` stability until finalization.

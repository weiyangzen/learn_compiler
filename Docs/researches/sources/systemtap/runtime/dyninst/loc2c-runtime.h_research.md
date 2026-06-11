# Research: sources/systemtap/runtime/dyninst/loc2c-runtime.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/loc2c-runtime.h`
Dyninst-specific overrides for generated location/deref operations, register fetch/store, user memory access macros, and no-op access-begin/end wrappers. It integrates translator-generated probe code with dyninst runtime helpers; risk is high because incorrect macro behavior directly affects generated probe correctness and fault handling.

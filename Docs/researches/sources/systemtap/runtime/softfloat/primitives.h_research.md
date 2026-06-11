# Research: sources/systemtap/runtime/softfloat/primitives.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/softfloat/primitives.h`
Declares low-level shift/jam, reciprocal approximation, multiply, negate, add, and subtract primitives for multiword arithmetic, with some inline definitions at higher `INLINE_LEVEL`s. Dependencies are `primitiveTypes.h` and preprocessor feature macros that decide whether functions are declared or macro/inline provided. Integration role is the shared primitive contract consumed by `softfloat.c`; risk is configuration sensitivity, since missing/extra macro definitions change which bodies must exist.

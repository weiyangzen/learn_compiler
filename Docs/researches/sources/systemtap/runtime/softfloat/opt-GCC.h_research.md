# Research: sources/systemtap/runtime/softfloat/opt-GCC.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/softfloat/opt-GCC.h`
GCC-oriented optimization header that defines fast integer typedefs/macros and optional inline builtins for CLZ and `__int128` multiplication helpers when `INLINE`, `SOFTFLOAT_BUILTIN_CLZ`, or `SOFTFLOAT_INTRINSIC_INT128` are enabled. Integration role is performance specialization behind SoftFloat’s generic interfaces. Study note: in this tree `platform.h` enables CLZ but comments out intrinsic int128, so many arithmetic fallbacks remain active.

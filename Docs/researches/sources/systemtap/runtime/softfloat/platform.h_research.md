# Research: sources/systemtap/runtime/softfloat/platform.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/softfloat/platform.h`
Platform tuning header for Linux x86_64 SoftFloat builds. It fixes `LITTLEENDIAN`, defines `INLINE`, enables `SOFTFLOAT_BUILTIN_CLZ`, and includes `opt-GCC.h`; `SOFTFLOAT_INTRINSIC_INT128` is deliberately commented out. Integration role is selecting endian/layout and optimization knobs for the whole SoftFloat subtree; risk is portability if reused outside the intended target.

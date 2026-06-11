# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/prfh-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfh-diagnostics.s`
Purpose: negative coverage for halfword-prefetch `prfh`. It validates hint parsing, scalar-index scaling `lsl #1`, vector-index rules for `z.s/z.d`, vector-base immediates as multiples of 2 in `[0,62]`, restricted predicates, and movprfx incompatibility. Risk: halfword forms are especially prone to off-by-one/off-by-scale matcher bugs.

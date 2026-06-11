# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/prfd-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfd-diagnostics.s`
Purpose: negative coverage for doubleword-prefetch `prfd`. It mirrors `prfb-diagnostics.s` but with doubleword-specific address scaling: scalar register shift `lsl #3`, vector-index shift rules, and vector-base immediate multiples of 8 up to 248. Study note: the file makes data-size-dependent addressing rules explicit.

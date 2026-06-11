# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/prfw-diagnostics.s

Source group: `group-006733-8abb3f50d286`
Grouped report: `Docs/researches/groups/group-006733-8abb3f50d286_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/prfw-diagnostics.s`
Purpose: negative coverage for word-prefetch `prfw`. It enforces hint parsing, scalar-index shift `lsl #2`, vector-index shift rules, vector-base immediates as multiples of 4 in `[0,124]`, restricted predicates, and movprfx hazards. Risk: this file combines both generic prefetch validation and size-specific addressing semantics.

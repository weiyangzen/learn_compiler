# Research: sources/llvm-project/llvm/test/MC/AArch64/fixup-out-of-range-edge.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/fixup-out-of-range-edge.s`
Purpose: edge-case range testing for `adr`, branches, literal loads, and `tbz`. It places targets exactly one unit beyond legal lower/upper bounds; integration is fixup range checking, with risk of off-by-one errors at architectural limits.

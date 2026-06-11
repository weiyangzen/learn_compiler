# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/decb-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/decb-diagnostics.s`
Negative test for scalar `decb`, validating the result register must be `x`, `mul` immediate bounds are `[1,16]`, and pattern operands reject illegal named and numeric variants. This is parser-heavy coverage for SVE vector-length decrement syntax.

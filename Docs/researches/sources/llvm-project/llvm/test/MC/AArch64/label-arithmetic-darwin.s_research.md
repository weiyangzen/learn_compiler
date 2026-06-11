# Research: sources/llvm-project/llvm/test/MC/AArch64/label-arithmetic-darwin.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/label-arithmetic-darwin.s`
Purpose: positive Darwin coverage for immediate expressions based on label differences in add/cmp/sub encodings. Important cases include local/private labels, forward references, shifts, and `.`; integration is Mach-O expression folding for immediate operands, with risk around subsection-aware label arithmetic.

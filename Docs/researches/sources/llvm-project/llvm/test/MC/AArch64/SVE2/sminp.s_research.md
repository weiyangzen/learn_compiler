# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sminp.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sminp.s`
Purpose: positive coverage for `sminp` across `.b/.h/.s/.d`, including legal MOVPRFX interactions. Integration role is backend regression protection for signed pairwise min encoding and disassembly. Study note: together with `smaxp.s`, it completes the integer pairwise min/max family in this subset.

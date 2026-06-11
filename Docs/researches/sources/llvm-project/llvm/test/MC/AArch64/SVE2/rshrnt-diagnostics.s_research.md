# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rshrnt-diagnostics.s`
Purpose: negative validation for `rshrnt`, identical in structure to `rshrnb-diagnostics.s` but for the top-half form. Integration role is immediate-range and width validation for the sibling opcode. Study note: the only semantic difference from `rshrnb` is which half of the result is targeted; operand legality is the same.

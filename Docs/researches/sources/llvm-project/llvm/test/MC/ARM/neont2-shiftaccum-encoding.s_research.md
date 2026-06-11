# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-shiftaccum-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-shiftaccum-encoding.s`
Thumb-2 test for shift-accumulate and insert families: `vsra`/`vrsra`, `vsli`, and `vsri`, including explicit 3-operand and assembler alias 2-operand forms. It heavily exercises immediate encoding, destination/source aliasing, and `d`/`q` width transitions. This is valuable integration coverage because alias syntax normalization is as important here as raw opcode emission.

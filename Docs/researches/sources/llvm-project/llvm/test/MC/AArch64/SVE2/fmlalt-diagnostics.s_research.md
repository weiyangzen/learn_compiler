# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalt-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmlalt-diagnostics.s`
Purpose: negative validation for `fmlalt`, structurally identical to `fmlalb-diagnostics.s` but for the top-half variant. It checks lane-source register range, lane bounds, width legality, and forbids use after predicated `movprfx`. Integration role is semantic regression protection for the sibling opcode. Study note: reading it beside `fmlalb-diagnostics.s` isolates only the opcode-family change; the operand rules are the same.

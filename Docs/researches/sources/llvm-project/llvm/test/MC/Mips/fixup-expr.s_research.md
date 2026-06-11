# Research: sources/llvm-project/llvm/test/MC/Mips/fixup-expr.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/fixup-expr.s`
Tests fixup evaluation/range handling for literal and label-difference expressions in 16-bit immediate contexts. It distinguishes signed/unsigned behavior (`addiu`, `andi`, `slti`), confirms exact final disassembly values, and under `ERR` verifies out-of-range diagnostics for expressions like `v_32769` or `.L2-.L0+1`. Integration role is constant folding plus range validation after fixup evaluation.

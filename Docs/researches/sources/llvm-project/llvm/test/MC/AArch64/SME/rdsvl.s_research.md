# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/rdsvl.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/rdsvl.s`
- Purpose: positive tests for `rdsvl` encoding across representative signed immediate extremes.
- Important symbols/config: checks `#0`, `#-1`, upper bound `#31`, lower bound `#-32`, including destination `xzr`.
- Dependencies/integration: MC and objdump feature-gating under SME.
- Risks/study notes: good compact reference for signed immediate encoding layout in this instruction.

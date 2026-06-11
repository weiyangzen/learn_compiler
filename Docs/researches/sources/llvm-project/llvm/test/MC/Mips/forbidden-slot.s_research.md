# Research: sources/llvm-project/llvm/test/MC/Mips/forbidden-slot.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/forbidden-slot.s`
Scheduling/assembler test for forbidden slots on MIPS64R6. Under `.set noreorder`, a `beqzc` followed by `b` is emitted as written; under reorder mode the assembler inserts `nop` to avoid an invalid slot sequence before the branch. Integration role is hazard handling in MC layer rather than encoding.

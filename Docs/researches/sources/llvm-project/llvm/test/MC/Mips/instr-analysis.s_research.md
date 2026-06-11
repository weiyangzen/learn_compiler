# Research: sources/llvm-project/llvm/test/MC/Mips/instr-analysis.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/instr-analysis.s`
Simple control-flow disassembly test with labels `foo`, `loc1`, `loc2`, `loc3`. It checks branch/jump target analysis and displayed resolved addresses for `jal`, `b`, `beq`, `bal`, and `j` in a small function. Integration role is objdump instruction-analysis correctness for local branch targets.

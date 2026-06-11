# Research: sources/llvm-project/llvm/test/MC/Mips/hex-immediates.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/hex-immediates.s`
Disassembly formatting test using `llvm-objdump --print-imm-hex`. It verifies decimal source immediates are rendered in hex in disassembly for `jal`, negative `addiu`, and positive memory offsets, while `lui $2, 2` is left unchecked. Integration role is output formatting, not assembly semantics.

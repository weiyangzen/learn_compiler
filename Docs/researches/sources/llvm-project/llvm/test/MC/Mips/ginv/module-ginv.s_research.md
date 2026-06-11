# Research: sources/llvm-project/llvm/test/MC/Mips/ginv/module-ginv.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/ginv/module-ginv.s`
Tests the `.module ginv` directive and resulting ABI flags emission. Assembly output should preserve `.module ginv`, and object attributes should show `ASEs` containing `GINV (0x20000)` in `MIPS ABI Flags`. Integration role is module-level feature declaration plumbing into ELF metadata.

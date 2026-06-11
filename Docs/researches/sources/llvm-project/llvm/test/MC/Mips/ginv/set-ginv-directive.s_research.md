# Research: sources/llvm-project/llvm/test/MC/Mips/ginv/set-ginv-directive.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/ginv/set-ginv-directive.s`
Checks `.set ginv` enables instruction use and encodes `ginvi $4` correctly for 32/64-bit R6. Purpose is local feature-state toggling, narrower than `.module`. Dependency is `llvm-mc -show-encoding`.

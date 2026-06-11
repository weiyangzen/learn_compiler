# Research: sources/llvm-project/llvm/test/MC/Mips/lit.local.cfg

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/lit.local.cfg`
Lit configuration gate: if `Mips` is not in `config.root.targets`, the whole directory is marked unsupported. It has no test logic beyond target availability. Integration role is keeping these MC tests out of unsupported builds.

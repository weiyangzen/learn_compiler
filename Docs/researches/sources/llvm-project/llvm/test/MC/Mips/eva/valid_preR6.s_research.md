# Research: sources/llvm-project/llvm/test/MC/Mips/eva/valid_preR6.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/eva/valid_preR6.s`
Positive encoding coverage for EVA on pre-R6 CPUs with `+eva`. It overlaps with `valid_R6.s` but additionally includes `lwle/lwre/swle/swre`, proving those mnemonics are legal and encoded before R6. Useful study note: comparing this file with `valid_R6.s` shows the revision split more clearly than the invalid tests do.

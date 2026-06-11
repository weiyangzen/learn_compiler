# Research: sources/llvm-project/llvm/test/MC/Mips/end-directive.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/end-directive.s`
Regression test that `.align` inside an `.ent`/`.end` function body does not break symbol sizing. Symbol `a` should still have `Value: 0x0` and `Size: 24`, showing `.end a` associates correctly despite the internal alignment directive. This guards parser/state handling around MIPS procedure directives.

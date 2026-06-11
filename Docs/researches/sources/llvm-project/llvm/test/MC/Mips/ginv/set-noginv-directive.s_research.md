# Research: sources/llvm-project/llvm/test/MC/Mips/ginv/set-noginv-directive.s

Source group: `group-006920-212276cf27df`
Grouped report: `Docs/researches/groups/group-006920-212276cf27df_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/ginv/set-noginv-directive.s`
Negative counterpart to the prior file: `.set noginv` should disable GINV instruction acceptance even when `-mattr=+ginv` is present. It asserts the feature-disabled error on `ginvi $4, 2`. Integration role is local directive precedence over command-line feature state.

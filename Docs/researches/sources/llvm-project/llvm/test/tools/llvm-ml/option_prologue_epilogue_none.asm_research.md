# Research: sources/llvm-project/llvm/test/tools/llvm-ml/option_prologue_epilogue_none.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/option_prologue_epilogue_none.asm`
Purpose: tests `OPTION PROLOGUE:NONE, EPILOGUE:NONE`. Important symbols/configuration: mixed-case option spelling, trivial `PROC`, and negative checks for auto-generated push/pop around `ret`. Dependencies/integration: prologue/epilogue synthesis control in proc lowering. Risks/study notes: confirms option parsing is case-insensitive and globally affects following procs.

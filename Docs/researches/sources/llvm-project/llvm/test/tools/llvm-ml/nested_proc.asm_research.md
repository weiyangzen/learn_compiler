# Research: sources/llvm-project/llvm/test/tools/llvm-ml/nested_proc.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/nested_proc.asm`
Purpose: tests nested `PROC`/`ENDP` handling and case-insensitive `ENDP` name matching. Important symbols/configuration: `t1`/`t1_nested` and `t2`/`t2_nested` pairs. Dependencies/integration: procedure stack tracking in the parser. Risks/study notes: output is simple; the key semantic is that nested procs are permitted and named matching ignores case.

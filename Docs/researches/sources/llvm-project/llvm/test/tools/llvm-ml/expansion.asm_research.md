# Research: sources/llvm-project/llvm/test/tools/llvm-ml/expansion.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/expansion.asm`
Purpose: tests normal vs forced macro/text expansion with `ECHO` and `%`. Important symbols/configuration: `EQU`, `TEXTEQU`, `%ECHO`, and `% mov eax, var`; shows that plain `ECHO var` prints literal text while `%ECHO var` expands to `276`. Dependencies/integration: exercises preprocessor expansion timing at directive and instruction level. Risks/study notes: leading-space variants show expansion is not tied to column 0.

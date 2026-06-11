# Research: sources/llvm-project/llvm/test/tools/llvm-ml/basic_data.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/basic_data.asm`
Purpose: tests basic data directives and `dup` expansion for bytes and floats, plus data in `.code`. Important symbols/configuration: `BYTE`, nested `dup`, `REAL4`, and verifying `.byte`/`.long` emission order. Dependencies/integration: covers expression expansion, duplication, and section switching. Risks/study notes: nested `dup` expansion order is the main semantic detail here.

# Research: sources/llvm-project/llvm/test/tools/llvm-ml/include.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/include.asm`
Purpose: tests explicit `/I` include-path resolution, imported constant, and imported macro. Important symbols/configuration: `include included.inc`, use of `Const` and `push_pop`. Dependencies/integration: depends on `included.inc` contents and macro expansion across files. Risks/study notes: a small but important include search-path smoke test.

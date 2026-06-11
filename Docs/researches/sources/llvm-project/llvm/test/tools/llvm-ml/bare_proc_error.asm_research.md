# Research: sources/llvm-project/llvm/test/tools/llvm-ml/bare_proc_error.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/bare_proc_error.asm`
Purpose: tests that `PROC`/instructions before any section are rejected. Important symbols/configuration: expects `expected section directive` on bare `foo PROC` and a follow-on diagnostic before `ret`. Dependencies/integration: parser/state-machine validation for section context. Risks/study notes: confirms procedure directives are not implicitly section-creating.

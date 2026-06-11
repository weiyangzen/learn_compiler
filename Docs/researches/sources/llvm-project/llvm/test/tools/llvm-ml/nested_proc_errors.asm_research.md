# Research: sources/llvm-project/llvm/test/tools/llvm-ml/nested_proc_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/nested_proc_errors.asm`
Purpose: negative test for mismatched nested `ENDP`. Important symbols/configuration: closes `t1` before `t1_nested`, expecting error naming current procedure. Dependencies/integration: procedure nesting stack validation. Risks/study notes: good guard against silent stack corruption in parser state.

# Research: sources/llvm-project/llvm/test/tools/llvm-ml/variable_redef_errors.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/variable_redef_errors.asm`
Purpose: negative tests for illegal variable redefinition and built-in symbol override. Important symbols/configuration: changing `equated_number` from 3 to 4, and redefining `@Line`/`@Version`. Dependencies/integration: symbol-table protection rules. Risks/study notes: reinforces that built-ins are reserved and immutable.

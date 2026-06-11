# Research: sources/llvm-project/llvm/unittests/CodeGen/DroppedVariableStatsMIRTest.cpp

Source group: `group-007232-0bcfedf41c11`
Grouped report: `Docs/researches/groups/group-007232-0bcfedf41c11_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/DroppedVariableStatsMIRTest.cpp`
- Purpose: MIR-level behavioral tests for `DroppedVariableStatsMIR`, specifically whether deleting debug values should count as dropped variable info after a pass.
- Key symbols: local helpers `createTargetMachine()` and `parseMIR()` build AArch64 machine state from inline MIR/IR text; each test calls `runBeforePass()` / `runAfterPass()` on a `MachineFunction`, then mutates MIR by erasing `DBG_VALUE` and sometimes a scoped instruction.
- Dependencies/integration/risks/study notes: depends on target initialization, MIR parsing, and debug metadata scope relationships (`DISubprogram`, `DILexicalBlock`, `inlinedAt`). The cases encode the intended scope-matching rules: same-scope deletion is not a drop if both die, child scopes can still imply a drop, unrelated scopes should not, and `inlinedAt` identity changes the outcome.

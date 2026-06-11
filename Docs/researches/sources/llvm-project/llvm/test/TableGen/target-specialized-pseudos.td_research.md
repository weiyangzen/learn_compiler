# Research: sources/llvm-project/llvm/test/TableGen/target-specialized-pseudos.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/target-specialized-pseudos.td`
Purpose: validates target overrides for standard pseudoinstructions using pointer-like register classes, plus missing-override, duplicate-override, and non-pseudo misuse diagnostics. Important symbols are `TargetSpecializedStandardPseudoInstruction<...>`, `RemapAllTargetPseudoPointerOperands<XRegs>`, `MY_LOAD_STACK_GUARD`, `PREALLOCATED_ARG`, `PATCHABLE_EVENT_CALL`, `PATCHABLE_TYPED_EVENT_CALL`, and `MY_MOV`; dependency is `llvm/Target/Target.td` with `-gen-instr-info`. Risks/study notes: this is a generator contract test for how target-specific pseudo overrides become opcodes/descriptors, and the pointer-like operand remapping rules are easy to break.

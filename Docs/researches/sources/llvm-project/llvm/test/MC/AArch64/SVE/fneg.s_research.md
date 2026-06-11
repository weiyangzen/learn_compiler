# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fneg.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fneg.s`
Purpose: positive tests for predicated unary `fneg` across `.h/.s/.d`, including MOVPRFX compatibility. Important checks lock down encodings and disassembly text under SVE/SME and unknown output without SVE. Integration role: guards unary FP negate opcode selection and prefix legality. Risks/study notes: because the operation is unary, tied-operand logic is absent; failures here usually point to opcode-table or MOVPRFX handling changes.

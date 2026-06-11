# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/PowerPC/unsupported-opcode.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/PowerPC/unsupported-opcode.s`
Purpose: negative test for unsupported pseudo/custom-inserter opcodes in exegesis. Important bits: `SELECT_I8` should fail with `Unsupported opcode: isPseudo/usesCustomInserter`. Dependencies/integration: validates front-end opcode filtering before snippet generation. Risks/study notes: tiny but important guardrail for opcode enumeration.

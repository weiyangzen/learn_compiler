# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/Mips/latency-GPR64.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/Mips/latency-GPR64.s`
Purpose: latency-mode smoke test for a 64-bit MIPS GPR opcode. Important bits: expects YAML for `AND64` and at least one `_64` register initialized to zero. Dependencies/integration: requires measurable MIPS execution support. Risks/study notes: minimal schema/initialization check only.

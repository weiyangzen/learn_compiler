# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/latency-by-opcode-name.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/latency-by-opcode-name.s`
Purpose: standard latency-mode smoke test by opcode name on AArch64. Important bits: expects `ADDXrr` in YAML with register initial values present. Dependencies/integration: requires actual executable/latency-measurable AArch64 host feature flags. Risks/study notes: intentionally does not overconstrain operand aliasing.

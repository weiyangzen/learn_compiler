# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-extension-C.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-extension-C.s`
Purpose: coverage for compressed-extension opcodes under `-mattr=+c`. Important bits: checks several `C_*` opcodes render with explicit immediate placeholders and plausible register selections. Dependencies/integration: validates extension gating and compressed-instruction operand printing. Risks/study notes: good source for how exegesis serializes compressed opcodes into YAML.

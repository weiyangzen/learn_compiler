# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/error-resolution.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/error-resolution.s`
Purpose: regression coverage for snippet generation of tricky AArch64 operand classes that used to remain uninitialized. Important bits: opcodes using omitted operand categories like `OPERAND_SHIFT_MSL`, `OPERAND_PCREL`, and implicit immediates, with checks that no initialization error appears and that throughput YAML shows concrete operands. Dependencies/integration: probes exegesis operand-resolution logic across latency and inverse-throughput modes. Risks/study notes: broad but brittle because it relies on exact synthesized operand values like `i_0x108` and `i_0x0`.

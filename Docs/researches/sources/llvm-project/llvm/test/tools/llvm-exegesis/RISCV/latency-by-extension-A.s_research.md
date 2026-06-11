# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-extension-A.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-extension-A.s`
Purpose: checks latency-mode snippet generation for several RISC-V atomic-extension opcodes under `-mattr=+a`. Important bits: `AMOAND_D`, `AMOADD_W`, `AMOMAXU_D`, `AMOMIN_W`, `AMOXOR_D` each must show sensible operand tying and register init. Dependencies/integration: exercises extension-aware opcode availability and snippet synthesis. Risks/study notes: strong signal when `+a` gating or operand tying breaks.

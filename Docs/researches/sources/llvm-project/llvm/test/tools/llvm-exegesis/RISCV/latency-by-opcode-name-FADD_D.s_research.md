# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-opcode-name-FADD_D.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/RISCV/latency-by-opcode-name-FADD_D.s`
Purpose: latency smoke test for floating-point extension opcode `FADD_D`. Important bits: requires `-mattr=+d`, expects rounding-mode immediate `i_0x7`, and floating register initialization. Dependencies/integration: validates F-extension/D-extension operand handling in exegesis. Risks/study notes: the rounding-mode operand is the notable nontrivial field.

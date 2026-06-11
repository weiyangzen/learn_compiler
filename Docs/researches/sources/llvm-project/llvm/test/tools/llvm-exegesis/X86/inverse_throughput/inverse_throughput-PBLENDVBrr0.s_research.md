# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-PBLENDVBrr0.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-PBLENDVBrr0.s`
Purpose: regression for inverse-throughput snippet generation of a tied-operand SSE opcode with upper-SSE registers disabled. Important bits: expects four explicit `PBLENDVBrr0` instructions, each tying dest and lhs and restricting registers to `XMM0-7`. Dependencies/integration: exercises loop repetitor plus x86-specific register filtering. Risks/study notes: operand tying and register-class restriction are the main contracts.

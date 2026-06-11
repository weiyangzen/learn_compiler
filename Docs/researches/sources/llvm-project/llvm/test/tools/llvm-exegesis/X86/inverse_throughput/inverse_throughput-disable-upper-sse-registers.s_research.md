# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-disable-upper-sse-registers.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/inverse_throughput/inverse_throughput-disable-upper-sse-registers.s`
Purpose: checks `-x86-disable-upper-sse-registers` constrains snippet registers to `XMM0-7`. Important bits: four `ADDPSrr` instructions in loop mode, all matching that reduced register set. Dependencies/integration: x86 register-selection policy in inverse-throughput mode. Risks/study notes: good canary for AVX/SSE register allocation changes.

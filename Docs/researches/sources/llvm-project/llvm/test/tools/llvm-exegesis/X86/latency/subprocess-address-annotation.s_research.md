# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-address-annotation.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-address-annotation.s`
Purpose: checks requested subprocess snippet address placement works. Important bits: `LLVM-EXEGESIS-SNIPPET-ADDRESS 20000`, runtime RIP capture/round-down, comparison against `0x20000`, and syscall exit on mismatch. Dependencies/integration: subprocess loader honoring fixed code address. Risks/study notes: page-rounding in the snippet shows setup code may precede the measured body.

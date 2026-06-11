# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-SYSENTER.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/latency-SYSENTER.s`
Purpose: confirms `SYSENTER` is rejected as unsupported in latency mode. Important bits: both duplicate and loop runs check the same unsupported-opcode message. Dependencies/integration: opcode filter/blacklist path. Risks/study notes: good example of exegesis refusing privileged/unsafe instructions.

# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-rsp.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-rsp.s`
Purpose: ensures subprocess mode can set `RSP` without crashing by restoring the real stack after setup. Important bits: mapped memory and `DEFREG RSP 100000`, then a store through `%rax`; failure mode checked is absence of segfault diagnostics. Dependencies/integration: special-case stack-pointer handling in subprocess setup. Risks/study notes: sensitive to setup ordering.

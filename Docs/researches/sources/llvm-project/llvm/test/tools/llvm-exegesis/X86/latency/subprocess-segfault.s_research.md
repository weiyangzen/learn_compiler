# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-segfault.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/subprocess-segfault.s`
Purpose: positive error-reporting test for snippet-caused segmentation faults. Important bits: `DEFREG RBX 10` and `movq (%rbx), %rax` should produce an error mentioning address `10`. Dependencies/integration: subprocess signal handling and fault-address reporting. Risks/study notes: tiny but valuable for diagnosing unsafe snippets.

# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-ADD32rm.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-ADD32rm.s`
Purpose: uops smoke test for memory-source add. Important bits: checks `ADD32rm` survives snippet prep and reporting. Dependencies/integration: complementary to `ADD32mr.s`. Risks/study notes: together these files guard operand-order-specific code paths.

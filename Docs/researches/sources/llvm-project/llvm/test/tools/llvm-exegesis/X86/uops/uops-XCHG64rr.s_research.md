# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-XCHG64rr.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-XCHG64rr.s`
Purpose: uops smoke test for register exchange. Important bits: checks only that `XCHG64rr` can be benchmarked in duplicate and loop modes. Dependencies/integration: ordinary uops benchmark path. Risks/study notes: minimal but useful for tied-def/use opcodes.

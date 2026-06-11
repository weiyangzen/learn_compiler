# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-alignment-page-boundary.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/latency/memory-annotations-alignment-page-boundary.s`
Purpose: negative parser test for memory mapping annotations with a non-page-aligned address. Important bits: `LLVM-EXEGESIS-MEM-DEF` plus `LLVM-EXEGESIS-MEM-MAP test1 65540`, expecting a parse error about page-size multiples. Dependencies/integration: snippet comment parser and subprocess-memory setup validation. Risks/study notes: the exact error message includes the normalized comment text.

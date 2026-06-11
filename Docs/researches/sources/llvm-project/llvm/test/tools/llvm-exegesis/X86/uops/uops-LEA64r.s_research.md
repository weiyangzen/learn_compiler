# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-LEA64r.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-LEA64r.s`
Purpose: uops config-generation test for `LEA64r`. Important bits: two expected addressing-mode configs with different base/index register patterns and displacements. Dependencies/integration: mirrors the latency LEA tests but in uops mode. Risks/study notes: good side-by-side check for shared config enumerators across modes.

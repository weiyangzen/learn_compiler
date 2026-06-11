# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-STD.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-STD.s`
Purpose: uops smoke test for `STD`. Important bits: duplicate and loop runs only need to emit a `STD` benchmark in `mode: uops`. Dependencies/integration: checks handling of a flags-affecting instruction. Risks/study notes: acceptance test only.

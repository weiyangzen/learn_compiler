# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-HLT.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-HLT.s`
Purpose: regression that loop-mode uops benchmarking of terminators like `HLT` does not crash. Important bits: `--dump-object-to-disk=0`, loop mode, large loop body size, and only a benchmark record is checked. Dependencies/integration: loop repetitor fallback/robustness path. Risks/study notes: specifically documents that terminators are special.

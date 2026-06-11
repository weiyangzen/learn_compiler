# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/immediates.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/immediates.s`
Purpose: sanity test that immediate operands are materialized in benchmark YAML. Important bits: `EXTRWrri` prepared-and-assembled snippet must render an `i_0x1` immediate. Dependencies/integration: a small check on operand serialization in exegesis output. Risks/study notes: helpful minimal repro for immediate formatting regressions.

# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/mulx-hi-read-advance.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/mulx-hi-read-advance.s`
- Purpose: regression for PR51495, checking Znver3 latency modeling for memory-form `mulx*` when a dependent consumer reads the low destination.
- Important symbols/configuration: two code regions, each `mulx* (%rdi), ...` followed by `add`; run under `-timeline -iterations=1`.
- Dependencies: `llvm-mca` Znver3 model, BMI2 `mulxl/mulxq` memory forms, load/execute pipeline modeling, and `FileCheck`.
- Integration role: locks in the expectation that RM `mulx*` is 2 uOps, 8-cycle latency, 1.0 throughput, and that a dependent `addl/addq` cannot execute until that latency clears.
- Risks: any fix to `WriteIMulH`/read-advance logic can shift these exact cycle counts; memory-form scheduling and register-result selection are both easy sources of off-by-one regressions.
- Study notes: both 32-bit and 64-bit cases are intentionally symmetric, so a mismatch between them would likely indicate width-specific scheduling data rather than test structure.

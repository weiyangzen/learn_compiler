# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/mulx-read-advance.s

Source group: `group-007163-018431068e97`
Grouped report: `Docs/researches/groups/group-007163-018431068e97_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/mulx-read-advance.s`
- Purpose: regression for PR51494, covering a missing read-advance on the implicit `EDX/RDX` input to memory-form `mulx*`.
- Important symbols/configuration: `mulxl (%rdi), %eax, %edx` and `mulxq (%rdi), %rax, %rdx`; `-iterations=2`, `-timeline`.
- Dependencies: Znver3 scheduling model, BMI2 implicit-source semantics for `mulx`, load-form latency accounting, and `FileCheck`.
- Integration role: verifies that when a destination aliases the implicit source register, the loop-carried dependence is reduced by the modeled read-advance rather than paying the full raw latency each iteration.
- Risks: this is a subtle scheduler edge because it combines implicit reads, destination aliasing, and a folded memory operand; a bug can preserve correct single-iteration latency while breaking recurrence behavior.
- Study notes: the 15-cycle total for two iterations is the useful signal here; it shows the second iteration does not wait a full extra 8 cycles before making progress.

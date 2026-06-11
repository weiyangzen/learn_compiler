# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-clflushopt.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-clflushopt.s`
Purpose: single-instruction test for `clflushopt (%rax)`. Important expected properties are `4 uOps / 5 cyc / 1.00 RT`, both `MayLoad` and `MayStore`, plus `HasSideEffects (U)`, with broad port usage including SBPort4 and SBPort23. Integration role: ensures llvm-mca treats cache-line writeback/flush as a side-effecting memory operation rather than an ordinary load. Risk: these instructions are microarchitecturally special, so model changes are likely policy-driven rather than derived from execution semantics.

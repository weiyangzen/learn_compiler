# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/read-advance-1.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/read-advance-1.s`
Purpose: demonstrates `ReadAfterLd` behavior for `vmulps (%rdi), %xmm1, %xmm2` after `vaddps` produces `%xmm1`. The comment explains the core point: the memory operand is evaluated before the register input is ready, so the multiply starts execution “in advance” relative to a strict dependency view. Integration role is floating-point read-advance regression; study note: the timeline is the key evidence, not the aggregate cycle count.

# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/adjust-vma.s

Source group: `group-007189-970d38f22013`
Grouped report: `Docs/researches/groups/group-007189-970d38f22013_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/adjust-vma.s`
Purpose: Assembly test for `llvm-symbolizer --adjust-vma`.

Important symbols/configuration: Defines function `foo` of size 12 with two trailing `nop`s; RUN lines compare normal lookup, adjusted lookup, and underflow/overflow behavior.

Dependencies: `llvm-mc`, `llvm-symbolizer`, `FileCheck`, x86 target.

Integration role: Verifies that reported source locations are offset-correct when a load-address delta is applied.

Risks: Test assumes exact addresses `0xa` and `0xb` within emitted object layout.

Study notes: The overflow case documents expected `??` fallback for addresses below the adjustment.

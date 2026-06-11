# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/avx512-super-registers-1.s

Source group: `group-007103-25230170eb34`
Grouped report: `Docs/researches/groups/group-007103-25230170eb34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/avx512-super-registers-1.s`
- Purpose: checks that `llvm-mca` correctly tracks register overlap between `zmm`, `ymm`, and `xmm` views of the same architectural register on generic `x86-64`.
- Important configuration: run with `-timeline -timeline-max-iterations=2`; mixes `vmulps` on `%zmm2`, then `vaddps` writing `%xmm2`, then later consumes `%ymm2`.
- Key symbols/data: despite mixing widths, the model should preserve the dependency chain and yield the shown long scheduler waits; all ops are single-uOp FP arithmetic on `SBPort0/SBPort1`.
- Dependencies/integration: depends on the register alias/super-register logic inside `llvm-mca`, not on a specific AVX-512 CPU model.
- Risks/study notes: the core risk is false independence between partial-width defs/uses. This file demonstrates that an `xmm` write to `%xmm2` must affect later `%ymm2` consumers.

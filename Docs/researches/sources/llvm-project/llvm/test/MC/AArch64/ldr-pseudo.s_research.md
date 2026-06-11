# Research: sources/llvm-project/llvm/test/MC/AArch64/ldr-pseudo.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/ldr-pseudo.s`
Purpose: comprehensive positive suite for the `ldr =...` pseudo. Key behaviors are direct `mov` lowering for encodable immediates, constant-pool creation per section/width, symbol and expression loads, macro expansion, section merging, and partial constant reuse; integration is one of the largest pseudo-instruction surfaces, with risk in pool deduplication, width separation, and cross-section pooling.

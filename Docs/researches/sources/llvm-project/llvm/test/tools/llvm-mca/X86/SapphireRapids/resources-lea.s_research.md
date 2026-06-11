# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-lea.s

Source group: `group-007141-ccfae7dda1d0`
Grouped report: `Docs/researches/groups/group-007141-ccfae7dda1d0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-lea.s`
Massive address-generation matrix for `lea` over 16/32/64-bit destinations, base/index/scale/displacement combinations, and zero/negative/large displacements. The critical scheduler distinction is that `leaw` is always 2 uOps with broad `SPRPort01`-centric pressure, while `leal/leaq` are 1-uOp, 1-cycle operations regardless of addressing complexity in the sampled cases. Risk/study note: this is a pure AGU/model test; it does not validate flags or memory because `lea` never loads.

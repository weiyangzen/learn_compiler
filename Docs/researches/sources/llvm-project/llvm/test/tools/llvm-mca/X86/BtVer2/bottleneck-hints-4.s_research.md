# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-4.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/bottleneck-hints-4.s`
Three-instruction dot-product-style reduction (`vmulps` then two `vhaddps`) with bottleneck reporting enabled. The important check is mixed causality: the first `vhaddps` is mostly blocked by `JFPA` interference while the second is blocked by the `%xmm3` RAW chain; this makes it a useful guard for combined resource and dependency hints.

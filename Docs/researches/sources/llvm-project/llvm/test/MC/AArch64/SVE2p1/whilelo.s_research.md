# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilelo.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilelo.s`
Encoding regression for `whilelo`, again spanning assembly, disassembly, feature gating, and roundtrip re-encoding. Important visible symbols are the PN8..PN15 forms, pair-list forms `{p0,p1}` through `{p14,p15}`, `.b/.h/.s/.d` suffixes, and `CHECK-UNKNOWN`; risk is that only a few register combinations exercise the underlying decoder tables.

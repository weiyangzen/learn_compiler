# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/compact.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/compact.s`
Positive test for `compact zD.{b|h}, pN, zM.{b|h}` with representative `b` and `h` forms. RUN lines cover assembly, disassembly, feature gating, and roundtrip encoding; risk is limited width coverage, since only byte and halfword forms appear.

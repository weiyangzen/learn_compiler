# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilelt-diagnostics.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/whilelt-diagnostics.s`
Assembler diagnostic test for `whilelt`. It checks invalid pattern selection, missing operands, missing PN suffixes, PN-range enforcement, and invalid predicate lists, so it complements the positive file by pinning the parser’s rejection path.

# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-cvtf.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-cvtf.s`
FEAT_FPRCVT regression for `scvtf`/`ucvtf` conversions between integer sources and floating destinations of differing widths (`h/s/d`). It is mainly about newly legal cross-width forms and their feature gating, with absent-feature disassembly expected to show `<unknown>`.

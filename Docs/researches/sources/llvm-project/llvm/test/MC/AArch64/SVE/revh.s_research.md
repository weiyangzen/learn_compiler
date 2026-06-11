# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/revh.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/revh.s`
Positive test for `revh`; it only exercises `.s` and `.d` forms, with standard feature-gate and `movprfx` compatibility checks. Study note: the progressive narrowing of legal widths across `revb`/`revh`/`revw` is visible directly from these files.

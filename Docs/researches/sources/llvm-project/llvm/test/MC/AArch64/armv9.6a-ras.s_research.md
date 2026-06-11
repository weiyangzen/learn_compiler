# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-ras.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-ras.s`
Short feature-gating test for `dc cigdvaps` and `dc civaps`, showing they require `+pops` and, for the first one, also `mte/memtag`. The file is useful because it exercises compound diagnostic wording rather than new parsing.

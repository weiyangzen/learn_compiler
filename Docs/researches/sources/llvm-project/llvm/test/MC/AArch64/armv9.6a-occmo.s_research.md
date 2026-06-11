# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-occmo.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.6a-occmo.s`
Feature-gated cache-maintenance regression for `dc civaoc`, `dc cvaoc`, `dc cigdvaoc`, and `dc cgdvaoc`, with `occmo` plus `mte/memtag` required for the tagged variants. The important dependency detail is compound feature predicates, not just one extension bit.

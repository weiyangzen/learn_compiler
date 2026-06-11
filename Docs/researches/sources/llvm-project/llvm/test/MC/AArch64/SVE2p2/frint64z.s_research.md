# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64z.s

Source group: `group-006742-2ae1bc7094f3`
Grouped report: `Docs/researches/groups/group-006742-2ae1bc7094f3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p2/frint64z.s`
Positive `/m` `frint64z` regression including legal predicated and unpredicated `movprfx` examples. This file’s main study value is showing how merge-predicated rounding ops can compose with movprfx without being rejected.

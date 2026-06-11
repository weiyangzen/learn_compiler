# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-chk.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.4a-chk.s`
Tests the `chkfeat x16` alias for `hint #40`, with comments explaining why the pretty mnemonic is only printed from v8.9-A onward even though FEAT_CHK is architecturally older. This is primarily a disassembler-printer policy regression rather than a new encoding test.

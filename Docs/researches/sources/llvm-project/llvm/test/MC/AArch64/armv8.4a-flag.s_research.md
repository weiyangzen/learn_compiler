# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-flag.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-flag.s`
Positive and negative MC test for Armv8.4-A flag-manipulation instructions. It covers `cfinv`, `setf8`, `setf16`, and `rmif`, verifies exact encodings under `-mattr=+v8.4a` or `+flagm`, and checks that disabling `flagm` emits `instruction requires: flagm`. Integration-wise this guards AArch64 feature gating and alias/register handling (`wzr`, `xzr`); the main risk is brittleness to exact diagnostic wording and output order.

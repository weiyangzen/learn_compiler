# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-ras.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-ras.s`
Covers new RAS system registers, split between read/write registers (`ERXPFGCTL_EL1`, `ERXMISC2_EL1`, etc.) and a read-only register (`ERXPFGF_EL1`). It verifies both legal encodings and the specific failure when trying to `msr` a read-only register. Study note: this file is mainly about sysreg access permissions, not feature toggling.

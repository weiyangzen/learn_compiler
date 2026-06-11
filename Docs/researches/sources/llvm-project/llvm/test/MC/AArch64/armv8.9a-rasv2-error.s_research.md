# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-rasv2-error.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.9a-rasv2-error.s`
Negative-only test proving `ERXGSR_EL1` is not writable even with `-mattr=+rasv2`. Its integration role is validating access permissions in the sysreg database, not just presence.

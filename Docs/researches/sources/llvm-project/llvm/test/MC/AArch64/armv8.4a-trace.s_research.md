# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-trace.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-trace.s`
Positive and negative coverage for Armv8.4 trace/debug additions: `TRFCR_EL1/EL2/EL12` system registers and `tsb csync`. The file proves acceptance under either `+v8.4a` or `+tracev8.4`, then checks that disabling the feature produces unreadable/unwritable sysreg errors and `instruction requires: tracev8.4` for `tsb`. Study note: sysreg failures here are feature-table misses, not permission bugs.

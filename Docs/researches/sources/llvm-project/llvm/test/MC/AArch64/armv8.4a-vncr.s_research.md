# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-vncr.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.4a-vncr.s`
Small regression for nested virtualization support around `VNCR_EL2`. It validates both `mrs` and `msr` encodings with `+v8.4a`, then checks readable/writable sysreg failures without the feature. This is a focused sysreg-availability gate.

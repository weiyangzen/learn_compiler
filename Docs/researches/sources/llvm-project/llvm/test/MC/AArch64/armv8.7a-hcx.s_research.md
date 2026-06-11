# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-hcx.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.7a-hcx.s`
Small sysreg availability test for `HCRX_EL2`. It checks both `mrs` and `msr` encodings with `+hcx` or `+v8.7a`, and verifies readable/writable sysreg failures otherwise. Integration role is simple feature-table validation.

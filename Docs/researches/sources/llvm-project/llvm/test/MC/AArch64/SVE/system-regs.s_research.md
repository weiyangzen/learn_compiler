# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/system-regs.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/system-regs.s`
Positive encode/disassemble regression for SVE system registers `ID_AA64ZFR0_EL1` and `ZCR_EL{1,2,3,12}` through `mrs`/`msr`, with no-SVE diagnostics and raw `S3_*` fallback disassembly under `-mattr=-sve`. This file ties named-register parsing to exact system instruction encodings and makes clear which names are just aliases over generic sysreg numbers.

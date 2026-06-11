# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-xaflag-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-xaflag-error.s`
Negative syntax guard for `xaflag`/`axflag`. It ensures these mnemonics do not accept MSR-like operands such as `S0_0_C4_C0_1, xzr`. This keeps flag-manipulation instructions distinct from generic system-register syntax.

# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-ssbs-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-ssbs-error.s`
Negative immediate-range test for `msr SSBS, #imm`. It proves `#16` is out of range and that without SSBS support the assembler reports an unrecognized writable sysreg/pstate target instead. This isolates pstate-immediate validation.

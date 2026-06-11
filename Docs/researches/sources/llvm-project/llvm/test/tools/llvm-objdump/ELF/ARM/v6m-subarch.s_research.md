# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6m-subarch.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/v6m-subarch.s`
Purpose: checks Thumb ARMv6-M decoding of `dmb` as `dmb sy`. Key config is `.arch armv6m`. Integration role is M-profile instruction decoding; risk is mnemonic alias formatting more than semantics.

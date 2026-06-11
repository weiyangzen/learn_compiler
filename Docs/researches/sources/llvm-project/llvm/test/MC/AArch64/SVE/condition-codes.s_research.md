# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/condition-codes.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/condition-codes.s`
Assembler alias test for SVE-specific condition-code names like `none`, `any`, `nlast`, `pmore`, and `tstop`. It does not require `+sve` because these are aliases over base AArch64 branch conditions, so it mainly protects mnemonic alias mapping and fixup generation.

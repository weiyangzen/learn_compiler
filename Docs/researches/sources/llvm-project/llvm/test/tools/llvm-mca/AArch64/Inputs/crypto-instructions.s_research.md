# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/crypto-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/crypto-instructions.s`
This file covers AArch64 crypto instructions across several generations: AES/SHA1/SHA256, Armv8.2-A SHA512 and bit-manipulation crypto (`eor3`, `rax1`, `xar`, `bcax`), and Chinese algorithms (`sm3*`, `sm4*`). A notable detail is mixed register classes: early lines use `z` registers while most later lines use `v/q/s`, so the file spans more than one encoding family and is sensitive to enabled subtargets. It functions as extension coverage input for assembler/`llvm-mca`; main risk is feature-fragmentation, since a target missing any one crypto subset will reject part of the corpus.

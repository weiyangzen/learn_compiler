# Research: sources/llvm-project/llvm/test/CodeGen/PowerPC/xxpermdi_mnemonics.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/PowerPC/xxpermdi_mnemonics.s`
LLVM IR + FileCheck test for mnemonic selection of Power8 vector permute/shuffle idioms. The important integration point is target/assembler mode: old AIX syntax expects `xxmrghd`/`xxmrgld`, while Linux or `+modern-aix-as` should emit `xxspltd`; `swap`, `mergehi`, and `mergelo` remain stable. Risk is mnemonic churn across assembler dialect support rather than semantic lowering.

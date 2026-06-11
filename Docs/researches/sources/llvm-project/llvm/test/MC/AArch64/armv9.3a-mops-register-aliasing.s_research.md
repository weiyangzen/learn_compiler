# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.3a-mops-register-aliasing.s

Source group: `group-006748-ff7283061e0a`
Grouped report: `Docs/researches/groups/group-006748-ff7283061e0a_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.3a-mops-register-aliasing.s`
Single-purpose negative test for MOPS `setp`/`setm`/`sete`, rejecting source and size register aliasing. Its job is to preserve a semantic constraint that is not visible from encoding alone.

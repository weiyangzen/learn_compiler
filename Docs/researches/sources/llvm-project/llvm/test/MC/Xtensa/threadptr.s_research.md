# Research: sources/llvm-project/llvm/test/MC/Xtensa/threadptr.s

Source group: `group-006985-ffa39c52a93d`
Grouped report: `Docs/researches/groups/group-006985-ffa39c52a93d_research.md`

## `sources/llvm-project/llvm/test/MC/Xtensa/threadptr.s`
This `+threadptr` suite checks `rur/wur` access to the `threadptr` register, with symbolic, dotted, and numeric (`231`) forms. Integration role is CSR mapping for TLS/thread-pointer support. Study note: this is ABI-relevant because thread-pointer register handling affects runtime code generation.

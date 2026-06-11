# Research: sources/llvm-project/llvm/test/MC/AArch64/directive-cpu-err.s

Source group: `group-006752-45bc15958535`
Grouped report: `Docs/researches/groups/group-006752-45bc15958535_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/directive-cpu-err.s`
Purpose: negative tests for `.cpu` parsing and extension modifiers. Key cases are unknown CPUs, unsupported extension names, and deliberate removal of `fp/simd/crc/crypto/lse/aes/sha2/sha3/sm4`; integration is CPU-name resolution and post-CPU feature diffs, with risk in modifier precedence.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/zero.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/zero.s`
Positive encoding and alias test for `zero`. It demonstrates that the instruction encodes a bitmask over ZA tiles and that many list spellings canonicalize to shorter aliases (`zero {za}`, `zero {za0.h}`, `zero {za0.s}`, etc.); several `.d` lists normalize to `.h` or `.s` aliases because they represent the same mask. This is especially ABI/tooling relevant because it fixes assembler canonicalization and objdump pretty-print behavior, with the main risk being surprising alias rewrites that can break tests after printer changes.

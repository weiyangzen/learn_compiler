# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/directive-arch.s`
Positive companion to the previous file, validating that `.arch` enables the right extension sets and implications. Key study point is the comment “SME2p1 should imply SME2”, then the successful use of `sqcvt`; the file also checks mixed feature bundles for `bfclamp` and `aesdimc`. This integrates `.arch` parsing with feature propagation logic and instruction availability.

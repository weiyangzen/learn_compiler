# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fminqv.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fminqv.s`
Positive encoding test for `fminqv` across `.8h/.4s/.2d`. It follows the same SVE2p1/SME2p1 assembly-disassembly and unknown-decoding pattern as sibling files.

Integration role: exact-byte contract for FP minimum reductions. Study note: useful as the plain-min counterpart to `fminnmqv.s`.

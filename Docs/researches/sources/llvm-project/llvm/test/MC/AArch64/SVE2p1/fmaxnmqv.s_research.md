# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxnmqv.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/fmaxnmqv.s`
Positive encoding file for `fmaxnmqv` across `.h/.s/.d` reductions into `v`. It verifies bytes, extension gating, unknown decoding, and re-encoding.

Integration role: exact-byte regression test for the max-number reduction opcode family. Study note: pairing with `fmaxqv.s` isolates NaN-handling opcode differences.

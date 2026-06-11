# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/faddqv.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/faddqv.s`
Positive encoding file for `faddqv` across `.8h/.4s/.2d`, with restricted predicates and `v` destinations. It checks `+sve2p1` or `+sme2p1`, exact bytes, unknown decoding, and re-encoding.

Integration role: MC regression coverage for floating reduction add. Study note: the repeated structure across `fmax*qv/fmin*qv` makes this a template for the group.

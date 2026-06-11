# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1w.s`
Positive encoding test for `ld1w` x2/x4 structured loads with scaled register offset and `mul vl` addressing. It checks exact bytes, feature gating under `+sve2p1` or `+sme2`, and unknown decoding without support.

Integration role: exact-byte regression coverage for structured word loads. Study note: one of a tightly parallel quartet with `ld1b/h/d`.

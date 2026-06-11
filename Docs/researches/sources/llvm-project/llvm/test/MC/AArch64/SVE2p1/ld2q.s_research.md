# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld2q.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld2q.s`
Positive encoding test for `ld2q {zA.q, zB.q}` with register-offset and `mul vl` addressing. It verifies bytes, disassembly, feature gating under `+sve2p1` or `+sme2p1`, and unknown decoding.

Integration role: MC regression coverage for 2-register quad tuple loads. Study note: wraparound register tuples like `{z31.q, z0.q}` are explicitly tested.

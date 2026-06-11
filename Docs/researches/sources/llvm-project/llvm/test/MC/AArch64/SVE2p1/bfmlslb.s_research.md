# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslb.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/bfmlslb.s`
Positive encoding/feature-gating test for `bfmlslb` in both full-vector and lane forms. It is enabled by `+sve2p1` or `+sme2`, uses `movprfx` examples, and checks exact bytes and unknown decoding without support.

Integration role: encoding-table coverage for widening BF16 long-bottom operations. Study note: `.s` destination plus `.h` sources is the key structural detail.

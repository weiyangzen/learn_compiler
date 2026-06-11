# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1b.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1b.s`
Positive encoding file for `ld1b` in `x2` and `x4` list forms, with register-offset and `mul vl` addressing. It checks exact bytes, `+sve2p1` or `+sme2` gating, objdump, and unknown decoding.

Integration role: MC encoding-table coverage for structured byte loads with PN counters. Study note: this file is a good reference for the addressing variants accepted by these new loads.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1h.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ld1h.s`
Positive encoding file for `ld1h` in x2/x4 forms with scaled register offset and `mul vl` addressing. It checks exact bytes, objdump output, and feature gating under `+sve2p1` or `+sme2`.

Integration role: exact-byte regression coverage for structured halfword loads. Study note: good comparative reference against the byte/word/dword structured-load siblings.

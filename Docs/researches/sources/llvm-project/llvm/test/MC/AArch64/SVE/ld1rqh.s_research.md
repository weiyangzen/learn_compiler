# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqh.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqh.s`
Purpose: positive encode/decode tests for `ld1rqh` with base-only, base+register `lsl #1`, and signed 16-byte-step offsets. Important symbols: canonical `{ z?.h }` output and shared SVE/SME acceptance. Integration role: regression anchor for the halfword replicate-quadword form. Risks/study notes: comparing `ld1rqh.s` with `ld1rqd.s` exposes the destination-size-dependent register shift rule.

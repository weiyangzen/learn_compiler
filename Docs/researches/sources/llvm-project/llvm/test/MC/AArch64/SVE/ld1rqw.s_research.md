# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqw.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqw.s`
Purpose: positive encode/decode tests for `ld1rqw` using base-only, base+register `lsl #2`, and signed 16-byte-step immediates. Important symbols: canonical vector-list printing and shared harness. Integration role: regression guard for the `.s` member of the replicate-quadword load family. Risks/study notes: simple file, but it is the byte/halfword/word/doubleword family midpoint for debugging.

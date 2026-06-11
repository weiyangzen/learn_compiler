# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqb.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqb.s`
Purpose: positive encode/decode tests for `ld1rqb` with base-only, base+register, and signed immediate offsets. Important symbols: canonical `{ z?.b }` printing and raw signed 16-byte-step offsets. Integration role: regression guard for replicated quad-byte block loads. Risks/study notes: this file’s addressing rules are simpler than gather loads but different from replicated scalar loads.

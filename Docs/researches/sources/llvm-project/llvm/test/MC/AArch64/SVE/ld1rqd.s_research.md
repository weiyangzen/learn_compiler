# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqd.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqd.s`
Purpose: positive encode/decode coverage for `ld1rqd` with base-only, base+register `lsl #3`, and signed 16-byte-step immediates. Important symbols: canonical vector-list printing and shared SVE/SME harness. Integration role: preserves the 64-bit-element replicate-quadword load behavior. Risks/study notes: the immediate is still stepped by 16 despite `.d` destination width.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqd-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqd-diagnostics.s`
Purpose: negative coverage for `ld1rqd`, the quadword-replicating load targeting `.d` elements. Important checks enforce signed immediate multiples of 16 in `[-128,112]`, reject `MUL VL`, require destination `.d`, demand scalar+scalar addressing with `lsl #3`, and forbid MOVPRFX-following use. Integration role: validates the size-specific addressing/typing rules for this replicate form. Risks/study notes: note the contrast with `ld1rqb/rqh/rqw`, where the required register shift matches element size.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqb-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rqb-diagnostics.s`
Purpose: negative coverage for `ld1rqb`, which replicates a 16-byte quadword-sized block into byte elements. Important checks enforce signed immediate multiples of 16 in `[-128,112]`, reject `MUL VL` suffix, require destination `.b`, enforce plain scalar+scalar addressing without shift, and flag MOVPRFX incompatibility. Integration role: validates one of the structure-replicating load forms with a distinct addressing model. Risks/study notes: immediate is raw bytes, not VL-scaled, which is easy to confuse with `ld1b`.

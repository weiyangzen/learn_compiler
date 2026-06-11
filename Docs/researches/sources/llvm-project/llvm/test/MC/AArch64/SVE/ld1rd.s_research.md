# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rd.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1rd.s`
Purpose: positive encode/decode coverage for `ld1rd` into `{ z?.d }` with no offset or max offset `#504`. Important symbols: shared SVE/SME acceptance and canonical vector-list printing. Integration role: preserves the simplest replicated 64-bit scalar load behavior. Risks/study notes: narrow file, mainly useful as an encoding anchor.

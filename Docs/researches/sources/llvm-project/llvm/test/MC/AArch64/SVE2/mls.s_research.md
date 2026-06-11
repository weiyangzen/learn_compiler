# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/mls.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mls.s`
Purpose: positive encoding tests for indexed `mls` on `.h/.s/.d`, with legal plain `movprfx` prefixing. Integration role is backend regression coverage for lane-indexed multiply-subtract. Study note: compare encodings against `mla.s`; the lane rules are identical and only the opcode field changes.

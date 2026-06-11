# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/mul.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/mul.s`
Purpose: positive tests for `mul` in full-vector `.b/.h/.s/.d` forms and indexed `.h/.s/.d` forms. Standard SVE2/SME gating, unknown fallback, and explicit bytes are used. Integration role is comprehensive opcode coverage across both syntax families. Study note: this file is one of the few that covers both plain triadic and indexed-lane encodings for the same mnemonic.

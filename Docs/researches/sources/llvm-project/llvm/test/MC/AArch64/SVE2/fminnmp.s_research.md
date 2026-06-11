# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fminnmp.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fminnmp.s`
Purpose: positive tests for `fminnmp` encodings and legal MOVPRFX combinations. It follows the standard `llvm-mc`/`llvm-objdump` matrix with SVE2/SME acceptance and unknown fallback. Integration role is backend opcode regression coverage. Study note: the prefixed cases intentionally use both predicated and plain `movprfx`, showing accepted sequencing.

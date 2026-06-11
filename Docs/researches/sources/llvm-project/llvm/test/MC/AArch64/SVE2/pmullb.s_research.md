# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/pmullb.s`
Purpose: positive encoding tests for generic `pmullb` widening from `.b -> .h` and `.s -> .d`. Standard SVE2/SME gating and unknown fallback apply. Integration role is opcode regression coverage for the non-AES widening polynomial multiply family. Study note: compare with `pmullb-128.s`; same mnemonic, different operand classes and feature requirements.

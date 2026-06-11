# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fdot.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fdot.s`
Purpose: broad positive coverage for SME2 `fdot` encodings and canonical assembly syntax.

Important symbols/configuration: five `RUN` patterns validate encoding, required-feature errors, objdump with `+sme2` vs `-sme2`, and byte-stream disassembly. The file covers:
- `za.s[wX, imm, vgx2]` and `vgx4` forms
- implicit `vgx2`/`vgx4` canonicalization from shorthand syntax
- scalar vector source, lane-indexed source, and vector-list source variants
- 2-register and 4-register source lists, including wraparound printing like `{ z31.h, z0.h, z1.h, z2.h }`

Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`, `sed`, SME2.

Integration role: acts as a matrix test for the instruction family’s many operand encodings and for printer canonicalization.

Risks/study notes: this file is especially regression-sensitive because the same logical op has many syntactic aliases and operand classes. The `<unknown>` checks also ensure SME2 opcodes do not accidentally decode under base AArch64.

# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fmlal.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fmlal.s`
Purpose: positive encode/decode coverage for SME2 `fmlal`.

Important symbols/configuration: standard MC/objdump/round-trip suite with `--no-print-imm-hex` in objdump. Covered forms include:
- scalar-vector sources like `z0.h, z0.h`
- lane-indexed scalar forms
- `vgx2` and `vgx4` list forms
- list-vs-list variants
- ZA slice selectors like `w8, 0:1`, `w10, 2:3`, `w11, 6:7`, including wraparound vector lists

Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`, `sed`, SME2.

Integration role: verifies encoding and canonical printing for widening FMLA-style instructions into `za.s`, including the special slice notation.

Risks/study notes: the file mixes scalar and list operand families under one mnemonic, so operand-class dispatch is nontrivial. The explicit printed ranges like `0:1`, `2:3`, `14:15` are part of the canonical syntax contract, not just parser sugar.

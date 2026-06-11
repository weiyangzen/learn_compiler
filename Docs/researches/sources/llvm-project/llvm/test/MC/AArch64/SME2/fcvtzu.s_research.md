# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtzu.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fcvtzu.s`
Purpose: positive encode/decode/disassembly coverage for SME2 `fcvtzu`.

Important symbols/configuration: `RUN` lines cover assembler emission, feature-gated rejection without `+sme2`, objdump round-trip with and without SME2, and a disassemble-from-bytes path. The file exercises 2-vector and 4-vector list forms, including canonical spacing changes such as `{z0.s, z1.s}` vs `{z0.s - z3.s}`.

Dependencies: `llvm-mc`, `llvm-objdump`, `FileCheck`, `sed`, SME2 feature bit.

Integration role: verifies exact encodings, canonical printed instruction text, and that missing SME2 causes `<unknown>` in disassembly.

Risks/study notes: several cases probe register-list boundary behavior near `z31`, so wrap/edge encoding stability matters. The dual syntax acceptance suggests parser aliases normalize to a canonical printed form.

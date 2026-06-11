# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtlt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fcvtlt.s`
Purpose: positive encoding tests for `fcvtlt` from half-to-single and single-to-double vector forms. The file verifies SVE2/SME acceptance, rejection without features, round-trip disassembly, and `<unknown>` without SVE2. Integration role is basic opcode coverage for widening FP conversion; risk is limited sample breadth because only two legal forms are encoded. Study note: the destination element size is the widened type (`z0.s` from `z1.h`, `z30.d` from `z31.s`).

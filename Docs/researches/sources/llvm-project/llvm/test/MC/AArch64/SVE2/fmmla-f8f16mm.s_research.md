# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f16mm.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fmmla-f8f16mm.s`
Purpose: positive encoding and disassembly coverage for `fmmla z*.h, z*.b, z*.b` under `+sve2,+f8f16mm`, with re-encoding round-trip validation. Integration role is specialized opcode coverage for FP8->FP16 matrix multiply. Risk is that multiple FMMLA variants make feature diagnostics easy to destabilize. Study note: the required feature error is explicitly `f8f16mm sve2`, not plain SVE2.

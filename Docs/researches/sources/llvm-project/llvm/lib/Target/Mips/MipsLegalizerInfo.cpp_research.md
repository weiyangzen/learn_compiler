# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsLegalizerInfo.cpp

Source group: `group-006537-e52be03ebd13`
Grouped report: `Docs/researches/groups/group-006537-e52be03ebd13_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsLegalizerInfo.cpp`
- Purpose: Declares GlobalISel legality rules for Mips and implements custom legalization for cases that cannot be directly selected.
- Important symbols/configuration:
  - `MipsLegalizerInfo::MipsLegalizerInfo` uses `getActionDefinitionsBuilder` to mark opcodes as legal, lower, custom, or libcall-based.
  - Helper structs/functions:
    - `TypesAndMemOps`
    - `isUnalignedMemmoryAccess`
    - `CheckTy0Ty1MemSizeAlign`
    - `CheckTyN`
  - Scalar baseline is mostly `s32` with `p0` as 32-bit pointer; vectors are gated on `ST.hasMSA()`.
- Dependencies/integration:
  - Depends on `MipsSubtarget` feature probes (`hasMSA`, `hasMips32r2`, unaligned-access support).
  - Uses `LegalizerHelper` and `MachineIRBuilder` for custom lowering.
  - Includes `llvm/IR/IntrinsicsMips.h` and translates MIPS intrinsics in `legalizeIntrinsic`.
- Integration role:
  - Defines the operand/type envelope that `MipsInstructionSelector` later assumes.
  - Custom legalization of `G_LOAD`/`G_STORE` splits odd-sized or disallowed-alignment scalar accesses into smaller legal operations.
  - Custom `G_UITOFP` uses the standard “add 2^52 bias in bit pattern” trick to avoid missing hardware unsigned-int-to-float support.
  - `legalizeIntrinsic` either maps MSA intrinsics to generic ops (`G_ADD`, `G_SUB`, `G_FDIV`, etc.) or directly to target opcodes for immediate forms like `ADDVI_*`.
- Risks:
  - Memory legalization logic assumes scalar sizes/memsizes `<= 64` bits and power-of-two/alignment properties; nonstandard cases are rejected.
  - Comments note 4-byte unaligned load/store legality via `lwl/lwr` and `swl/swr`; correctness depends on selector support matching that policy.
  - `legalizeIntrinsic` returns `true` even through the default path, so unsupported intrinsic handling depends on upstream dispatch guarantees.
- Study notes:
  - The legality table is the best summary of what GlobalISel Mips actually supports in this subset: mostly 32-bit scalar integer, selected 64-bit/FP paths, and MSA vectors.
  - Intrinsic lowering here is a key bridge from Clang/IR-level MIPS builtins into either generic vector ops or exact MSA instructions.

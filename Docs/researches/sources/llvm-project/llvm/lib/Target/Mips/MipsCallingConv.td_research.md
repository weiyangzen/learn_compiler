# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsCallingConv.td

Source group: `group-006533-91ba00865889`
Grouped report: `Docs/researches/groups/group-006533-91ba00865889_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsCallingConv.td`
- Purpose: TableGen source for MIPS calling conventions, return conventions, byval handling, varargs behavior, and callee-saved register sets across O32/N32/N64/FastCC/MIPS16/DSP-related cases.
- Important symbols/configuration:
  - Predicate helpers:
    - `CCIfSubtarget`, `CCIfSubtargetNot`.
    - `CCIfOrigArgWasFloat`, `CCIfOrigArgWasF128`, `CCIfOrigArgWasNotVectorFloat`.
    - `CCIfSpecialCallingConv` consults `MipsCCState`.
  - Return convention fragments:
    - `RetCC_F128SoftFloat`, `RetCC_F128HardFloat`, `RetCC_F128`.
    - `RetCC_MipsO32`, `RetCC_MipsN`, `RetCC_Mips`.
  - Argument convention fragments:
    - `CC_MipsO32`, `CC_MipsO32_FP32`, `CC_MipsO32_FP64`, `CC_MipsO32_FP`.
    - `CC_MipsN`, `CC_MipsN_SoftFloat`, `CC_MipsN_VarArg`.
    - `CC_Mips_FastCC`, `CC_MipsO32_FastCC`, `CC_MipsN_FastCC`.
    - Dispatch roots: `CC_Mips_FixedArg`, `CC_Mips_VarArg`, `CC_Mips`.
  - Special case:
    - `CC_Mips16RetHelper` activated through `MipsCCState::Mips16RetHelperConv`.
  - Callee-saved lists:
    - `CSR_O32*`, `CSR_N32*`, `CSR_N64*`, `CSR_Mips16RetHelper`, `CSR_Interrupt_*`.
- Dependencies:
  - Generated code depends on `MipsSubtarget` queries and `MipsCCState` extension state.
  - Consumed by SelectionDAG and GlobalISel calling-convention assignment code.
- Integration role: declarative ABI source of truth for argument/return placement and preserved register sets.
- Risks:
  - Several rules depend on original IR type metadata surviving lowering (`OrigTy` checks for float/f128/vector-float behavior).
  - F128 handling is explicitly workaround-heavy because legal types become lowered `i64` pairs.
  - O32 argument passing is split between this file and other code (`MipsISelLowering.cpp` comment), so studying ABI behavior requires both sides.
- Study notes:
  - Start from bottom dispatchers (`RetCC_Mips`, `CC_Mips`) and chase delegates upward.
  - Pay attention to endianness and soft-float predicates; they materially change register assignment.

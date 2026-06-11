# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVCallingConv.cpp

Source group: `group-006562-c820228d75a7`
Grouped report: `Docs/researches/groups/group-006562-c820228d75a7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVCallingConv.cpp`
- Purpose: implements RISC-V argument/return lowering for standard CC, `Fast`, and `GHC`, including ABI- and extension-specific register/stack assignment.
- Important symbols: `CC_RISCV`, `RetCC_RISCV`, internal `CC_RISCV_Impl`, `CC_RISCV_FastCC`, `CC_RISCV_GHC`, `CC_RISCVAssign2XLen`, `allocateRVVReg`, and the many static register lists for GPR/FPR/RVV argument banks.
- Dependencies: `CCState`, `CCValAssign`, `RISCVSubtarget`, `RISCVMachineFunctionInfo`, `RISCVTargetLowering`, `DataLayout`, and target ABI/extension queries such as `hasStdExtZfinx`, `hasStdExtZdinx`, `hasVInstructions`, `isPExtPackedType`.
- Integration role: central backend ABI policy point used by lowering; it decides when values stay in scalar/FP/vector regs, spill to stack, get bitcast/custom-reg treatment, or are passed indirectly. The comments explicitly push some aggregate coercion decisions to frontends.
- Risks: behavior is highly feature-conditional and ABI-sensitive; several paths are marked interim/TODO (`RVV` CC, ILP32E vararg/alignment compatibility). Return-value restrictions (`ValNo > 1`, packed double cases) are easy ABI regression points. Nested-function static-chain handling hard-fails for CF-protection with E ABIs.
- Study notes: track the decision order in `CC_RISCV_Impl` carefully: special `nest`, return restrictions, hard-float ABI use, `Z*inx` integer-FP paths, vararg alignment fixup, split/pending logic, then vector/indirect fallback. The `FastCC` and `GHC` implementations are separate policies, not tweaks of the standard path.

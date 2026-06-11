# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSEISelLowering.cpp

Source group: `group-006539-2835f69e9d05`
Grouped report: `Docs/researches/groups/group-006539-2835f69e9d05_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSEISelLowering.cpp`
- Purpose: main SelectionDAG lowering implementation for MIPS32/64 “SE” targets. It configures legal types/ops in the constructor, custom-lowers unsupported or target-specific DAG nodes, performs MIPS-specific DAG combines, and expands many MSA/DSP pseudos into real machine CFG/instruction sequences.
- Important symbols/config:
  - `NoDPLoadStore` (`mno-ldc1-sdc1`) forces `f64` loads/stores to split into two `i32` accesses via `lowerLOAD`/`lowerSTORE`.
  - `getPreferredVectorAction()` widens small MSA vectors so instruction rail size matches `.h/.w/.d`.
  - Constructor is the policy table: `addRegisterClass`, `setOperationAction`, `setCondCodeAction`, `setTargetDAGCombine`, and many subtarget gates (`hasDSP`, `hasMSA`, `hasMips32r6`, `isR5900`, `isGP64bit`, `useSoftFloat`).
  - MSA helpers: `addMSAIntType`, `addMSAFloatType`; DSP/MSA intrinsic lowering lives in `lowerINTRINSIC_*`.
  - Custom inserters: `emitBPOSGE32`, `emitMSACBranchPseudo`, `emitCOPY_*`, `emitINSERT_*`, `emitFILL_*`, `emitLD/ST_F16_PSEUDO`, `emitFPEXTEND/FPROUND`, `emitFEXP2_*`.
- Dependencies visible here:
  - Core LLVM codegen DAG APIs (`SelectionDAG`, `ISD`, `MachineInstrBuilder`, `MachineBasicBlock`, `MachineMemOperand`).
  - MIPS target-specific enums/classes from `MipsISelLowering`, `MipsSubtarget`, `MipsRegisterInfo`, `MipsMachineFunction`, and `IntrinsicsMips`.
- Integration role:
  - Bridges generic LLVM IR/legalized DAGs to MIPS-specific nodes such as `MipsISD::Mult`, `VEXTRACT_*`, `VSHF`, `ILVEV`, `ThreadPointer`, etc.
  - Encodes feature-specific behavior for DSP, MSA, r6, R5900, FR mode, and ABI width before instruction selection.
  - Rewrites some pseudos after ISel by building new machine blocks and PHIs, so it affects both node selection and later machine CFG shape.
- Risks:
  - Heavy feature gating means regressions are easy when adding new subtarget combinations; R5900 and r6 paths are especially specialized.
  - Endianness handling appears in several vector/f64 helpers (`lowerMSASplatZExt`, `getBuildVectorSplat`, split f64 load/store/bitcast) and is easy to get subtly wrong.
  - Many intrinsics do immediate-range validation with `report_fatal_error`; frontend/IR mismatches surface as hard backend failures.
  - The helper `isConstantOrUndefBUILD_VECTOR()` returns true if any operand is constant/undef, despite its name reading like an “all operands” predicate; behavior may be intentional in `lowerBUILD_VECTOR`, but the naming is a review hazard.
- Study notes:
  - Read constructor first: it is the backend capability matrix.
  - Then trace `LowerOperation()` dispatch to see which generic ops become custom nodes/libcalls.
  - For vector lowering, follow `lowerBUILD_VECTOR`, `lowerVECTOR_SHUFFLE`, then `PerformDAGCombine`.
  - For emitted pseudos, study the comments above each `emit*` function; they document exact machine expansions well.

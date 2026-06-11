# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVGlobalRegistry.h

Source group: `group-006582-13cb0b060a31`
Grouped report: `Docs/researches/groups/group-006582-13cb0b060a31_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVGlobalRegistry.h`
- Purpose: central SPIR-V backend registry for preserving LLVM type/value identity after lowering to GMIR. It maps LLVM `Type`/`Value`/`Function` concepts to SPIR-V `OpType*`, constant, global-variable, and function-definition machine instructions, and tracks per-vreg SPIR-V type assignments.
- Important symbols:
  - `SPIRVGlobalRegistry : public SPIRVIRMapping`: extends generic duplicate tracking with SPIR-V-specific state.
  - `VRegToTypeMap`, `SPIRVToLLVMType`: bidirectional-ish mapping between vregs, SPIR-V type instructions, and original LLVM types.
  - Function/call tracking: `FunctionToInstr`, `FunctionToInstrRev`, `InstrToFunction`, `ForwardCalls` handle function pointers and forward calls.
  - Opaque/untyped pointer recovery: `DeducedElTys`, `DeducedNestedTys`, `AssignPtrTypeInstr`, `FunResPointerTypes`.
  - Mutation/metadata registries: `MutatedAggRet`, `ValueAttrs`, `AliasInstMDMap`, `Reg2GO`.
  - Type creation APIs: `getOrCreateSPIRVType*`, `getOrCreateSPIRVPointerType*`, `getImageType`, `getOrCreateVulkan*`, `getOrCreateOpType*`.
  - Constant/global builders: `buildConstantInt/FP`, `getOrCreateConst*`, `buildGlobalVariable`, `getOrCreateGlobalVariableWithBinding`.
  - Validation/query helpers: `getPointeeType`, `getPointerStorageClass`, `isScalarOrVectorOfType`, `isBitcastCompatible`, `invalidateMachineInstr`.
- Dependencies: relies on `SPIRVIRMapping`, `SPIRVTypeInst`, `SPIRVInstrInfo`, `MachineIRBuilder`, LLVM IR `Type`/`Value`/`Constant`, `TypedPointerType`, and target `DataLayout`.
- Integration role: this is the stateful backbone used by IR translation, instruction selection, and post-lowering validation to ensure unique header/type/constant emission and consistent type recovery across machine functions.
- Risks:
  - Heavy mutable global-like state per module/function; stale entries are possible if `invalidateMachineInstr`/replacement paths are missed.
  - Pointer typing is reconstructed from multiple registries; opaque-pointer edge cases can diverge.
  - `CurMF` context switching is manual and easy to misuse.
  - Many APIs assume exact SPIR-V invariants and return nullable `SPIRVTypeInst`; callers must defend carefully.
- Study notes: read this with the `.cpp` implementation and `SPIRVIRMapping.h`; the most important mental model is “unique SPIR-V definition emission plus late type recovery for opaque pointers and forward references.”

# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVGlobalRegistry.cpp

Source group: `group-006581-7d734af96c3f`
Grouped report: `Docs/researches/groups/group-006581-7d734af96c3f_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVGlobalRegistry.cpp`
- Purpose: implementation of the SPIR-V global/type registry that preserves and materializes SPIR-V type, constant, decoration, and global-object information after LLVM IR lowering. It is the backend’s canonical mapping between LLVM types/values and SPIR-V type/constant instructions and virtual registers.
- Core responsibilities:
  - Type creation/cache: `getOrCreateSPIRVType`, `createSPIRVType`, `restOfCreateSPIRVType`, `getOpType*` helpers build `OpType*` instructions for scalars, vectors, arrays, structs, pointers, images, samplers, pipes, cooperative matrices, opaque/unknown types, and function types.
  - Constant creation/cache: `getOrCreateConstInt/FP/Vector/...`, `buildConstantInt/FP`, `getOrCreateUndef`, `getOrCreateConstNullPtr`, `buildConstantSampler`.
  - Register/type bookkeeping: `assignSPIRVTypeToVReg`, `VRegToTypeMap`, `SPIRVToLLVMType`, duplicate tracking, pointer storage-class handling, and invalidation when machine instructions disappear.
  - IR-side semantic helpers: `buildAssignType`, `buildAssignPtr`, `updateAssignType`, `replaceAllUsesWith`, plus aliasing/layout decoration emitters.
- Important behavior/configuration:
  - Integer widths are normalized by `adjustOpTypeIntWidth`; sub-byte and non-power-of-two widths require specific extensions like `SPV_INTEL_int4` or `SPV_ALTERA_arbitrary_precision_integers`.
  - Layout-sensitive storage classes are recognized by `storageClassRequiresExplictLayout`, driving struct member offsets and array stride decoration emission.
  - Pointer types default to `i8` pointees when the LLVM side is untyped or unsupported, matching the emit-intrinsics pass’s fallback strategy.
  - Function-entry insertion is carefully centralized in `createConstOrTypeAtFunctionEntry`, which preserves required SPIR-V ordering and continued-instruction adjacency.
- Dependencies/integration: heavily depends on `SPIRVSubtarget`, `SPIRVInstrInfo`, `SPIRVUtils`, LLVM `MachineIRBuilder`/GlobalISel APIs, data layout, builtin lowering, and the IR pass above. `SPIRVEmitIntrinsics` populates deduced type metadata; this registry turns that into stable SPIR-V machine-level objects.
- Risks:
  - Type uniqueness and caching are subtle; several helpers adjust LLVM types purely to keep duplicate tracking consistent with SPIR-V canonicalization.
  - Pointer/layout correctness is storage-class-sensitive; explicit-layout vs non-layout caching mismatches would be dangerous.
  - `invalidateMachineInstr` documents intentionally stale mappings in some cases, which is pragmatic but brittle if later passes query dead/outdated registers.
  - Some special cases are vendor/extension specific, including AMD runtime-array sentinel sizing, masked gather/scatter pointer vectors, and Intel continued instructions.
- Study notes: start from `getOrCreateSPIRVType` and `createConstOrTypeAtFunctionEntry`; those two routines explain most of the registry’s architecture. Then read `buildGlobalVariable`, `buildAssignPtr`, and layout-decoration helpers to understand how IR annotations become final SPIR-V declarations.

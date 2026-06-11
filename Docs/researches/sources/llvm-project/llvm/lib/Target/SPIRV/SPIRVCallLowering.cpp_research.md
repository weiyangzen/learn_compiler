# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCallLowering.cpp

Source group: `group-006580-9a4748bfdfb6`
Grouped report: `Docs/researches/groups/group-006580-9a4748bfdfb6_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVCallLowering.cpp`
- Purpose: GlobalISel call/return/formal-argument lowering for the SPIR-V backend, including builtin substitution, entry-point emission, function typing, and indirect-call support.
- Important symbols/configuration:
  - `lowerReturn` emits `OpReturn`/`OpReturnValue`, except for internal service functions marked by `SPIRV_BACKEND_SERVICE_FUN_NAME`.
  - `getFunctionControl` maps LLVM attributes and memory effects to SPIR-V `FunctionControl` bits, including `OptNoneEXT` when supported.
  - `fixFunctionTypeIfPtrArgs` rebuilds function types when opaque pointers would otherwise collapse distinct SPIR-V function signatures.
  - `getArgSPIRVType` is the main argument-type recovery path. It handles typed pointers, pointee attrs, `spv_assign_type`, `spv_assign_ptr_type`, and fallback typed-pointer reconstruction.
  - `getExecutionModel` maps kernel/HLSL shader entry points to SPIR-V execution models.
  - `lowerFormalArguments` emits `OpFunction`, `OpFunctionParameter`, names, decorations, entry-point/linkage metadata, and function-pointer decorations.
  - `lowerCall` handles builtin replacement via `SPIRV::lowerBuiltin`, forward-decl emission for external functions, `OpFunctionCall`, `OpFunctionPointerCallINTEL`, return-type assignment, and alias/noalias decorations.
  - `produceIndirectPtrType` constructs function-pointer types in `CodeSectionINTEL` or fallback `Function` storage class.
- Dependencies: `SPIRVGlobalRegistry`, SPIR-V target/subtarget utilities, metadata helpers, SPIR-V intrinsics, LLVM `CallLowering`, function metadata, and the generated builtin database (`SPIRVBuiltins.h`).
- Integration role: central bridge from LLVM IR call semantics into machine-level SPIR-V instructions and type records. It also front-loads enough declaration/type info for later emission/hoisting.
- Risks:
  - Pointer typing is recovered from multiple side channels; missing attrs/intrinsics leaves fallback behavior that may be less precise.
  - Several paths assume single-register args/returns.
  - Entry-point lowering hard-fails on missing or unsupported `hlsl.shader` values.
  - Indirect calls require `SPV_INTEL_function_pointers`; otherwise compilation aborts.
- Study notes: read in three passes: return lowering, formal-argument/function-definition emission, then call lowering. The `SPIRVGlobalRegistry` interactions are the backbone.

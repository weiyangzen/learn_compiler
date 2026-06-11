# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVEmitIntrinsics.cpp

Source group: `group-006581-7d734af96c3f`
Grouped report: `Docs/researches/groups/group-006581-7d734af96c3f_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVEmitIntrinsics.cpp`
- Purpose: legacy `ModulePass` plus new-PM wrapper backend pass that rewrites LLVM IR into SPIR-V-specific intrinsics, preserving high-level information that GlobalISel/IRTranslator would otherwise lose: aggregate constants/undefs, typed pointer intent, names, decorations, global initializers, loop controls, and some builtin semantics.
- Core state/symbols: `SPIRVEmitIntrinsics` owns per-module/per-function inference state such as `AggrConsts`, `AggrConstTypes`, `AggrStores`, `TodoType`, `TypeValidated`, `FDeclPtrTys`, `Named`, and `GVUsers`. The hidden flag `spirv-emit-op-names` controls broader `OpName` emission.
- Main mechanics:
  - Prepasses normalize awkward IR: `preprocessUndefs`, `preprocessCompositeConstants`, `simplifyNullAddrSpaceCasts`, `preprocessBoolVectorBitcasts`, zero-length-array GEP simplification, masked gather/scatter conversion, FP fast-math default constant seeding.
  - Type recovery is central: `deduceElementType*`, `deduceNestedTypeHelper`, `reconstructType`, and `deduceOperandElementType` try to recover pointee/composite structure from uses, defs, function calls, builtin demangling, and metadata. Unresolved pointers temporarily fall back to `i8` via `TodoType`.
  - IR rewriting replaces ordinary ops with SPIR-V intrinsics such as `spv_gep`, `spv_bitcast`, `spv_insertv`, `spv_extractv`, `spv_load/store`, `spv_alloca`, `spv_cmpxchg`, `spv_switch`, `spv_inline_asm`, `spv_unreachable`, plus `spv_assign_type`, `spv_assign_ptr_type`, `spv_assign_name`, decoration intrinsics, and constant tracking.
- Dependencies/integration: tightly coupled to `SPIRVGlobalRegistry`, `SPIRVSubtarget`, builtin demangling/parsing helpers, LLVM IR pattern matching, loop metadata, target lowering flags, and SPIR-V extension availability. It bridges frontend-ish LLVM IR and later SPIR-V GMIR selection by encoding otherwise-lost semantics as intrinsics and metadata.
- Extension/configuration gates: many transforms are conditional on target capabilities, including `SPV_INTEL_variable_length_array`, `SPV_INTEL_function_pointers`, `SPV_INTEL_masked_gather_scatter`, `SPV_INTEL_memory_access_aliasing`, `SPV_INTEL_unstructured_loop_controls`, `SPV_KHR_abort`, and `SPV_KHR_float_controls2`.
- Risks:
  - Type deduction is heuristic and explicitly incomplete in places; several `FIXME`/`TODO` comments admit unreliable GEP type recovery and deferred postprocessing.
  - The pass mutates instruction/result types (`PHI`, `spv_extractv`, aggregate lowering to `i32`) to satisfy current IRTranslator limits; this is fragile and backend-specific.
  - Global initializer emission is distributed per function using `GlobalVariableUsers` and “first definition” fallback, which is subtle and worth checking for odd modules.
  - Pointer-cast/type-assign insertion tries to reuse/update existing intrinsics; incorrect reuse could propagate stale pointee types across users.
- Study notes: read `runOnModule` then `runOnFunction` first; most behavior becomes clear from the three phases inside a function: preprocess, forward type annotation, backward operand repair, then visitor-based instruction replacement.

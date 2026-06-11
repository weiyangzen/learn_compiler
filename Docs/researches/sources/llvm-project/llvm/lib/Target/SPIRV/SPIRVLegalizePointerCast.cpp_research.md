# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizePointerCast.cpp

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizePointerCast.cpp`
- Purpose: function pass that removes `spv_ptrcast`-based IR patterns that Logical SPIR-V cannot represent directly, mainly around loads/stores through mismatched aggregate/vector pointer types.
- Important symbols: `SPIRVLegalizePointerCastImpl`, `buildAssignType` (emits `spv_assign_type` and updates `SPIRVGlobalRegistry`), `getPointerToFirstCompatibleType`, `buildLegalizedLoad`, `buildLegalizedStore`, vector helpers (`loadVectorFromVector`, `loadVectorFromArray`, `loadVectorFromMatrixArray`, `storeVectorFromVector`, `storeArrayFromVector`, `storeMatrixArrayFromVector`), and `legalizePointerCast`.
- Dependencies/integration: tightly coupled to `SPIRVGlobalRegistry`, `SPIRVSubtarget`, `SPIRVTargetMachine`, and SPIR-V intrinsics like `spv_gep`, `spv_bitcast`, `spv_insertelt`, `spv_extractelt`; runs as both new-PM and legacy `FunctionPass`.
- Behavior notes: collects all `spv_ptrcast` intrinsics first, rewrites each user class explicitly (`load`, `store`, `spv_store`, `spv_gep`, `spv_assign_ptr_type`), then erases deferred dead instructions; unhandled users are `llvm_unreachable`, reflecting the pass’s “must cover all ptrcast uses” design.
- Risks/study notes: many branches rely on strong type-shape assumptions and `assert`/`llvm_unreachable`; compatibility checks are permissive for vectors/arrays but not general aggregates; preserving alignment is handled for loads/stores but other metadata is not obviously copied; this file is core for understanding how LLVM IR aggregate memory layouts are normalized into SPIR-V-friendly access chains.

# Research: sources/llvm-project/mlir/lib/Dialect/OpenMP/Transforms/OpenMPOffloadPrivatizationPrepare.cpp

## Purpose

This file implements `PrepareForOMPOffloadPrivatizationPass`, which prepares host-side OpenMP target code for delayed privatization when `omp.target nowait` creates deferred target tasks. For private variables that need mapping, it moves the host copy from stack-like lifetime to heap-managed lifetime so the target task can safely use it after the original scope would otherwise end.

## Important APIs and data structures

- The pass derives from generated `PrepareForOMPOffloadPrivatizationPassBase`.
- `runOnOperation()` operates on `ModuleOp` and skips modules marked as target-device modules through `omp::OffloadModuleInterface`.
- Target selection uses `hasPrivateVars(targetOp)` and `isTargetTaskDeferred(targetOp)`, where deferred currently means `targetOp.getNowait()`.
- Private symbol handling uses `findPrivatizer()` to resolve `omp::PrivateClauseOp` from target private symbols.
- Heap allocation uses `LLVM::lookupOrCreateMallocFn`, `LLVM::lookupOrCreateFreeFn`, `LLVM::CallOp`, `LLVM::LoadOp`, and `LLVM::StoreOp`.
- `createFuncOpForRegion()` clones `PrivateClauseOp` init/copy/dealloc regions into always-inline `LLVM::LLVMFuncOp`s and rewrites `omp.yield` to `llvm.return`.
- `allocateHeapMem()` computes allocation size through module `DataLayout` and type ABI alignment.

## Control flow

The pass walks each `omp.target` in a host module. For each private variable, it resolves the privatizer and skips variables that do not need mapping, are captured by copy, or otherwise do not require heap persistence. For variables needing persistence, it allocates heap memory sized for the mapped variable pointer type, initializes it through the privatizer init region, optionally applies firstprivate copy logic, and then rewrites relevant `omp.map.info` operations and member map entries to use the heap pointer instead of the original host pointer.

If a dealloc region exists, the pass creates one cleanup `omp.task` after the target operation. It wires a fake dependence from the target to the cleanup task using the first heap allocation as the dependency variable, calls the dealloc helper inside the cleanup task, and then calls `free`. Finally it replaces the target's private operands with the new values and appends the fake `depend(out: ...)` to the target when needed.

## Dependencies

The pass depends on MLIR slice/dominance/data-layout/rewriter infrastructure, LLVM dialect function call utilities, LLVM dialect operations, OpenMP dialect operations and interfaces, generated OpenMP pass declarations, and LLVM debug/format utilities.

## Integration points

This pass sits before LLVM IR translation for OpenMP offload when deferred target tasks and delayed privatization are present. It depends on prior mapping preparation that gives private variables corresponding `omp.map.info` entries. It consumes `PrivateClauseOp` init/copy/dealloc regions, target private symbols, map member chains, module data layout, and OpenMP task dependency operands.

## Risks

- The pass asserts that the module has a data layout spec; modules without one are not handled.
- It assumes mapped values for private variables are `omp.map.info` results and that `varPtr` has LLVM pointer type.
- The ordering logic for rewriting map/member chains relies on dominance and a local user set; unusual map graph shapes could be missed.
- Helper function names are derived from privatizer symbols with `_init`, `_copy`, and `_dealloc`, so name collisions are possible if multiple privatizers share names in the same module scope.
- The cleanup dependency uses the first heap allocation as a fake dependency variable. That is pragmatic but semantically delicate if dependency handling changes.
- If heap allocation fails to produce a value, the code emits an error but continues through a value path that expects a valid allocation.

## Test/build signals

Tests should cover `omp.target nowait` with private and firstprivate mappings, by-copy map captures that should be skipped, value-privatized variables requiring load/store around heap memory, map member rewriting, cleanup task emission with dealloc and `free`, and host/device module filtering. Build coverage comes from `MLIROpenMPTransforms` linking LLVM dialect and OpenMP dialect APIs.

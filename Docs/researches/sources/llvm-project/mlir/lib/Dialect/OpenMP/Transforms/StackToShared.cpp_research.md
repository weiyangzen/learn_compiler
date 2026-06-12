# Research: sources/llvm-project/mlir/lib/Dialect/OpenMP/Transforms/StackToShared.cpp

## Purpose

This file implements the `StackToSharedPass`, which replaces selected `llvm.alloca` stack allocations in OpenMP target-device code with OpenMP shared-memory allocation operations. The goal is to place allocations in device shared memory when their use pattern requires visibility across parallel execution in generic target contexts.

## Important APIs and data structures

- `StackToSharedPass` derives from generated `omp::impl::StackToSharedPassBase`.
- `shouldReplaceAllocaWithDeviceSharedMem()` combines `omp::opInSharedDeviceContext()` with `omp::allocaUsesRequireSharedMem()`.
- `insertDeviceSharedMemDeallocation()` inserts `omp.free_shared_mem` before region exits dominated by the allocation block.
- The pass rewrites `LLVM::AllocaOp` to `omp::AllocSharedMemOp`.
- Non-default LLVM pointer address spaces are handled only for the narrow pattern of one `LLVM::AddrSpaceCastOp` user.
- `DominanceInfo` identifies exit blocks where deallocation is required.

## Control flow

The pass runs on an `LLVM::LLVMFuncOp`. It first checks that the containing OpenMP offload module exists and is a target-device module. It walks `LLVM::AllocaOp` operations in the function, filters them through shared-device-context and use-requirement predicates, creates an `omp.alloc_shared_mem` with the alloca element type, array size, and alignment, replaces uses, and erases the original allocation. For non-default address-space allocas, it replaces uses of the address-space cast and defers deletion until after the walk. After each replacement, it inserts `omp.free_shared_mem` operations at dominated region exits.

## Dependencies

The pass depends on LLVM dialect operations, OpenMP dialect shared-memory operations, OpenMP utility predicates from `Utils.cpp`, MLIR pass and dominance infrastructure, and generated OpenMP pass declarations.

## Integration points

This pass integrates with `MLIROpenMPUtils` for the semantic decision of whether an allocation is in a shared device context and whether its uses require shared memory. It also relies on `AllocSharedMemOp` and `FreeSharedMemOp` verification in the OpenMP dialect implementation for alignment checks. Downstream lowering must know how to translate `omp.alloc_shared_mem` and `omp.free_shared_mem`.

## Risks

- Non-default address-space handling asserts a single `addrspacecast` user, so unsupported multi-use patterns can fail in asserts.
- Deallocation insertion is based on blocks with no successors dominated by the allocation block; complex control flow may need careful testing to avoid leaks or double frees.
- The pass is intentionally target-device-only and generic-context-sensitive. Incorrect offload module attributes or execution-mode detection in utility code can cause missed or extra rewrites.
- It replaces all uses of eligible allocas; consumers that expected stack lifetime semantics must be compatible with shared-memory lifetime.

## Test/build signals

Tests should cover eligible and ineligible target-device allocations, uses inside OpenMP parallel regions and call arguments, GEP/address-space-cast use chains, generic vs non-generic target execution, deallocation placement at multiple exits, and pass no-op behavior on host modules. Build signal is successful compilation into `MLIROpenMPTransforms` with `MLIROpenMPUtils`.

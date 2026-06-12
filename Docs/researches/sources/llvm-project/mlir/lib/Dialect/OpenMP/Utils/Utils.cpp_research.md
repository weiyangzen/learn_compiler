# Research: sources/llvm-project/mlir/lib/Dialect/OpenMP/Utils/Utils.cpp

## Purpose

This file implements shared OpenMP dialect utility predicates used to decide when allocations must be moved to device shared memory and whether an operation is located in an OpenMP shared device context.

## Important APIs and data structures

- `mlir::omp::allocaUsesRequireSharedMem(Value alloc)` recursively analyzes uses of an allocation-like value.
- `mlir::omp::opInSharedDeviceContext(Operation &op)` determines whether an operation executes in a target-device context where shared memory replacement is meaningful.
- The private helper `allocaUseRequiresSharedMem(const OpOperand &use)` classifies direct uses that require shared memory.
- The code recognizes `omp::ParallelOp`, `CallOpInterface`, `LLVM::AddrSpaceCastOp`, `LLVM::GEPOp`, `omp::BlockArgOpenMPOpInterface`, `omp::PrivateClauseOp`, `omp::TargetOp`, `omp::DeclareTargetInterface`, and `omp::OffloadModuleInterface`.

## Control flow

`allocaUsesRequireSharedMem` recursively walks each use. Address-space casts and GEPs are treated as forwarding operations whose results are reanalyzed. Direct uses require shared memory when passed to OpenMP parallel reductions, function calls, or most operations inside an OpenMP parallel region. Private-clause uses inside a parallel region are exempt only when the referenced `omp.private` symbol has data sharing type `Private`; firstprivate and other types still require shared memory.

`opInSharedDeviceContext` rejects `omp.parallel` itself, host modules, non-target-device modules, and cases where the operation is inside a parallel region that is not properly nested under a target. It accepts operations in generic `omp.target` execution mode and declare-target device functions, while rejecting host-only declare-target functions.

## Dependencies

The implementation depends on the OpenMP dialect public utility header, LLVM dialect ops, OpenMP dialect ops/interfaces, MLIR symbol lookup, `CallOpInterface`, and LLVM range helpers.

## Integration points

`StackToShared.cpp` consumes both exported predicates to decide which `llvm.alloca` operations are replaced by `omp.alloc_shared_mem`. The code also integrates with target execution mode analysis from `TargetOp::getKernelExecFlags()` and with private clause symbols defined in the OpenMP dialect.

## Risks

- Recursive use analysis can miss operations that semantically forward pointers but are not `LLVM::AddrSpaceCastOp` or `LLVM::GEPOp`.
- The private-clause exemption relies on a `private_syms` attribute name and symbol lookup; malformed or evolving private-clause encodings can break the predicate.
- Shared context classification depends on target execution mode and declare-target metadata being present and verified.
- Calls are conservatively treated as requiring shared memory, which can cause extra shared-memory promotion.

## Test/build signals

Tests should exercise direct parallel-region uses, reduction vars, private vs firstprivate clauses, call operands, GEP/address-space-cast chains, host vs target-device modules, generic vs non-generic target regions, and declare-target host/nohost behavior. Build coverage comes through `MLIROpenMPUtils` and the `StackToSharedPass` tests that use it.

# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/VectorTransferSplitRewritePatterns.cpp

## Purpose

This file implements target-independent splitting of out-of-bounds vector transfer operations into an in-bounds fast path and a partial slow path. The transformation rewrites eligible `vector.transfer_read` and `vector.transfer_write` operations so the final transfer is marked fully in-bounds, with temporary stack storage used for slow-path boundary handling.

## Important APIs/data structures

- `createInBoundsCond` builds the runtime conjunction proving a transfer is fully in-bounds.
- `splitFullAndPartialTransferPrecondition` checks high-level eligibility.
- `getCastCompatibleMemRefType` computes a memref type that can represent either the original base or temporary allocation.
- `castToCompatibleMemRefType` emits `memref.memory_space_cast` and/or `memref.cast`.
- `createSubViewIntersection` computes source and destination subviews for the overlapping partial region.
- Read slow-path builders: `createFullPartialLinalgCopy` and `createFullPartialVectorTransferRead`.
- Write slow-path builders: `getLocationToWriteFullVec`, write-side `createFullPartialLinalgCopy`, and `createFullPartialVectorTransferWrite`.
- Allocation helper: `getAutomaticAllocationScope`.
- Main API: `mlir::vector::splitFullAndPartialTransfer`.
- Pattern wrapper: `VectorTransferFullPartialRewriter`.
- Public population API: `populateVectorTransferFullPartialPatterns`.

## Control Flow

The split precondition rejects 0-D transfers, non-minor-identity maps, transfers with no out-of-bounds dimension, and transfers already directly under `scf.if`. The main splitter also rejects masked reads/writes and supports a `ForceInBounds` mode that only stamps all transfer dimensions as in-bounds.

For real splitting, the rewriter creates an in-bounds condition by checking each out-of-bounds dimension: `index + vector_size <= memref_dim`. It allocates one vector-shaped temporary memref in the nearest automatic allocation scope outside loop-like parents, computes a compatible memref type for the original base and temporary, and builds an `scf.if` returning the selected memref plus transfer indices.

For reads, the fast path yields the original base and original indices. The slow path either fills/copies into the temporary using `linalg.fill` plus `memref.copy`, or clones the original vector transfer read and stores the result into the temporary through `vector.type_cast`. The original read is retargeted to the selected memref/indices and marked fully in-bounds.

For writes, the first conditional chooses whether the full vector write should target the original base or the temporary. The original write is cloned with the selected location and marked in-bounds. A second conditional runs only on the slow path and either copies the overlapping temporary subview back to the original base or clones a transfer write from a loaded temporary vector.

## Dependencies

The file depends on Affine, Arith, Linalg, MemRef, SCF, structured op utilities, Vector transform declarations, pattern rewriting, vector interfaces, and LLVM small-vector utilities.

## Integration Points

- `splitFullAndPartialTransfer` is the central utility used by `VectorTransferFullPartialRewriter`.
- `VectorTransformsOptions::vectorTransferSplit` selects no split, force-in-bounds, linalg-copy slow paths, or vector-transfer slow paths.
- The transformation produces `scf.if`, stack `memref.alloca`, casts, subviews, fills/copies, and retargeted vector transfers for downstream lowering.
- The generated final transfer has all `in_bounds` flags set, which simplifies later vector lowering.

## Risks

- Only minor-identity transfer maps are supported.
- Masked transfer reads and writes are rejected.
- Transfer rank zero is unsupported.
- The temporary allocation is placed in an automatic allocation scope selected by a heuristic that avoids loop scopes; unusual region structure may affect lifetime or legality.
- Compatible memref type computation requires same rank and strided layouts.
- The slow-path copy logic assumes equal transfer/base ranks and would need rank-reducing subviews for broader cases.
- The pattern avoids direct recursion by rejecting transfers immediately under `scf.if`, which can miss nested opportunities.

## Test/build signals

Tests should cover read splitting with linalg-copy and vector-transfer slow paths, write splitting with both slow-path strategies, force-in-bounds mode, dynamic and static in-bounds condition folding, memory-space casts, compatible memref types with dynamic shapes/strides, partial subview intersection sizes, all-in-bounds attribute stamping, rejection of masked and non-minor-identity transfers, rejection under `scf.if`, and allocation placement around loops and automatic allocation scopes.

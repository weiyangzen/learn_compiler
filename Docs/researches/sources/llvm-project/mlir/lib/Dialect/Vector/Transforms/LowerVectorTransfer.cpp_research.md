# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorTransfer.cpp

## Purpose
This file lowers `vector.transfer_read` and `vector.transfer_write` permutation maps and simple memref transfers into lower-level vector load/store operations.

## Important APIs/data structures
Utility functions include `inverseTransposeInBoundsAttr`, `extendVectorRank`, and `extendMaskRank`. Permutation-map patterns include `TransferReadPermutationLowering`, `TransferWritePermutationLowering`, `TransferWriteNonPermutationLowering`, and `TransferOpReduceRank`. Load/store lowering patterns are `TransferReadToVectorLoadLowering` and `TransferWriteToVectorStoreLowering`. Public entry points are `populateVectorTransferPermutationMapLoweringPatterns` and `populateVectorTransferLoweringPatterns`.

## Control Flow
Permutation lowering rewrites transfer-read maps into minor-identity maps plus `vector.transpose`, rewrites transfer-write maps by transposing the vector before a minor-identity write, expands non-permutation writes by adding unit vector/mask dimensions, and reduces leading broadcast dimensions in reads followed by `vector.broadcast`. The load/store lowering checks optional max transfer rank, rejects masked wrapper cases, verifies minor-identity or minor-identity-with-broadcast maps, requires memref sources/destinations with unit minor stride and matching element types, rejects out-of-bounds dimensions, then emits `vector.load`/`vector.store` or rank-1 masked load/store.

## Dependencies
Dependencies include MemRef IR, Vector lowering declarations, Vector IR operations reachable through the header, affine map utilities, and pattern rewriting.

## Integration Points
Vector transform ops expose both transfer permutation-map lowering and direct transfer lowering. These patterns are a bridge between high-level transfer ops and lower-level vector load/store operations, while more complex masked, out-of-bounds, permuted, or strided cases are left for Vector-to-SCF or mask materialization.

## Risks
Several patterns reject `vector.mask` wrapper cases, so pass ordering with mask lowering matters. Transfer-write tensor semantics return a replacement value, while memref semantics return empty `Value()` to signal success; callers must handle that convention. In-bounds attributes must be transposed consistently with vector shape permutations. There is an unreachable duplicate `return Value();` after transfer-write permutation success in the inspected source, harmless but worth noting for cleanup.

## Test/build signals
Tests should cover read/write permutation maps, broadcast-leading read rank reduction, non-permutation write unit-dim insertion, in-bounds transposition, direct transfer read to load, transfer write to store, rank-1 masked load/store, out-of-bounds rejection, non-unit stride rejection, element-type mismatch, tensor versus memref transfer semantics, and max-rank filtering.

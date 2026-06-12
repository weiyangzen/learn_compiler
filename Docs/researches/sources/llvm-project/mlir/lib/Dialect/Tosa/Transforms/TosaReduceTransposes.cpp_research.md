# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaReduceTransposes.cpp

## Purpose
Implements an optimization pass that removes redundant `tosa.transpose` operations by hoisting transposes through elementwise fan-in chains and folding them into constants, inverse transposes, and selected reshapes.

## Important APIs/data structures
- `TosaReduceTransposes` is the pass adapter.
- `collectFanIn` builds valid dependency cones ending at `ConstOp`, `ReshapeOp`, or `TransposeOp`.
- `buildMappedToValue` overloads create the hoisted/folded equivalent for elementwise ops, `TransposeOp`, `ReshapeOp`, and `ConstOp`.
- `permsToValues`, `permsToTransposeInfo`, and `totalTransposeOrder` track speculative conversions and final replacement order.

## Control Flow
The pass scans transposes in a single-block function region, groups work by permutation, collects eligible fan-ins, builds speculative replacement chains without making them live, then decides which transposes can be replaced without leaving duplicated non-constant fan-in chains. Replacements are applied in reverse order, followed by reverse post-order dead-code deletion.

## Dependencies
Depends on TOSA ops, TOSA conversion utilities such as `applyTOSAPermutation` and shape constants, MLIR IR traversal utilities, `IRRewriter`, LLVM `TypeSwitch`, `SetVector`, and standard stack/set containers.

## Integration Points
Useful after canonicalization and before lowering to reduce layout-conversion overhead. It complements layerwise constant folding by folding constants itself for cases not covered by the generic constant-fold pass.

## Risks
Only single-block regions are processed. Dense attribute transposition uses raw byte copying based on element bit width and assumes byte-addressable element sizes. Speculative conversions may insert dead ops even when replacement is rejected, relying on the final DCE walk. Dynamic or incompatible types cause skips or pass failure in unexpected invariant violations.

## Test/build signals
Tests should cover inverse transpose cancellation, hoisting through elementwise chains and `mul` with shift operand, reshape folding for `N` to singleton-expanded shapes, dense constant transposition, shared dependency cones that must not duplicate work, identity transpose skips, and DCE of rejected speculative chains.

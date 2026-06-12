# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/VectorMaskElimination.cpp

## Purpose

This file implements a small vector mask elimination utility. It tries to prove that scalable `vector.create_mask` operations are all true, replaces them with `vector.constant_mask` all-true masks, and relies on existing folds in vector operations and `vector.mask` to remove redundant mask use.

## Important APIs/data structures

- `resolveAllTrueCreateMaskOp` analyzes one `vector.create_mask`.
- `UnknownMaskDim` records mask dimensions that require value-bounds analysis.
- `VscaleRange` supplies minimum and maximum vscale assumptions.
- `ScalableValueBoundsConstraintSet::computeScalableBound` computes lower bounds for unknown mask dimension operands.
- Public API: `mlir::vector::eliminateVectorMasks`.

## Control Flow

`eliminateVectorMasks` exits immediately when no vscale range is available or when the function is external. It collects all `vector.create_mask` operations in the function into a worklist, sets insertion at the function entry, and attempts to resolve each mask.

For each mask, the resolver first checks every dimension operand. Constant integer operands must be at least the fixed mask dimension size and cannot satisfy scalable dimensions. Constant vscale-multiplier operands must be large enough for the scalable dimension. Unknown operands are collected for later analysis.

Unknown dimensions are checked with scalable value-bounds analysis. The resolver requires a lower bound that is at least the mask dimension size. If the lower bound is non-scalable, the corresponding mask dimension must also be fixed-size. Once all dimensions are proven full, the original create-mask is replaced by a `vector.constant_mask` with `ConstantMaskKind::AllTrue`.

## Dependencies

The file depends on static value utilities, scalable vector value-bounds analysis, vector transform declarations, and function interfaces.

## Integration Points

- This utility is called over `FunctionOpInterface` operations, not as an isolated rewrite pattern in this file.
- It relies on downstream or existing canonicalization folds to erase all-true masks after replacement.
- It is specifically useful for scalable vector code where all-true-ness may depend on vscale range assumptions rather than purely static dimensions.

## Risks

- Fixed-size mask elimination is intentionally not handled.
- Without `VscaleRange`, the utility does nothing.
- The proof is conservative; failure to compute a scalable lower bound leaves the mask unchanged.
- Only `vector.create_mask` is analyzed directly.
- Incorrect vscale range assumptions could incorrectly classify a mask as all true.

## Test/build signals

Tests should cover constant integer dimensions, constant vscale multiplier dimensions, unknown dimensions proven by scalable bounds, unknown dimensions that fail bounds analysis, scalable dimensions with non-scalable lower bounds, external functions, missing vscale ranges, and follow-up canonicalization of all-true masks on masked vector operations.

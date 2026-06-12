# Research: sources/llvm-project/mlir/include/mlir/Dialect/MemRef/Transforms/ComposeSubView.h

## Purpose
Declares rewrite pattern population for composing nested `memref.subview` operations into simpler equivalent view operations.

## Important APIs/data structures
The public API is `mlir::memref::populateComposeSubViewPatterns(RewritePatternSet &patterns, MLIRContext *context)`. It forward-declares `MLIRContext` and `RewritePatternSet`.

## Control flow
No transformation logic is implemented here. Callers provide a pattern set and context; the implementation appends rewrite patterns that are later applied by a greedy or pass-driven pattern driver.

## Dependencies
The header depends only on MLIR rewrite pattern and context declarations. The actual patterns depend on MemRef subview semantics in implementation files.

## Integration points
Used by MemRef canonicalization or transformation passes that simplify chains of subviews before lowering, alias analysis, or bufferization.

## Risks
Subview composition must preserve offsets, sizes, strides, rank reduction, and dynamic/static attribute separation. Bugs can produce incorrect memory views even when types remain valid.

## Test/build signals
Compilation validates the declaration. Canonicalization tests with nested subviews, dynamic offsets, static strides, and rank-reducing cases are the important behavioral signals.

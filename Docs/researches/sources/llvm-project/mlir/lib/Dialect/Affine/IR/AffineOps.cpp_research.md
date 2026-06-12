# Research: sources/llvm-project/mlir/lib/Dialect/Affine/IR/AffineOps.cpp

## Purpose
`AffineOps.cpp` is the main implementation file for MLIR's affine dialect operations. It defines dialect initialization, affine inlining legality, parsing/printing, verification, folding, canonicalization, builder helpers, loop-like interface behavior, memory effects, and index linearization/delinearization rewrites for the affine IR layer.

## Important APIs/data structures
- Dialect hooks: `AffineDialect::initialize`, `materializeConstant`, and `AffineInlinerInterface`.
- Legality helpers: `isTopLevelValue`, `getAffineScope`, `getAffineAnalysisScope`, `isValidDim`, `isValidSymbol`, `isValidAffineIndexOperand`, and `verifyDimAndSymbolIdentifiers`.
- Map/set utilities: `parseDimAndSymbolList`, `canonicalizeMapAndOperands`, `canonicalizeSetAndOperands`, `fullyComposeAffineMapAndOperands`, `makeComposedAffineApply`, `makeComposedFoldedAffineApply`, `makeComposedAffineMin`, and folded min/max builders.
- Operation implementations: `AffineApplyOp`, `AffineForOp`, `AffineIfOp`, `AffineLoadOp`, `AffineStoreOp`, `AffineMinOp`, `AffineMaxOp`, `AffinePrefetchOp`, `AffineParallelOp`, `AffineYieldOp`, affine DMA ops, vector load/store ops, `AffineDelinearizeIndexOp`, and `AffineLinearizeIndexOp`.
- Rewrite patterns: `SimplifyAffineOp`, affine min/max deduplication/merge/order patterns, if simplification patterns, loop-bound canonicalization, and index linearization/delinearization cancellation patterns.
- Core data structures are `AffineMap`, `IntegerSet`, `AffineExpr`, `AffineValueMap`, `ValueRange`, `OpFoldResult`, `MutableOperandRange`, and MLIR operation regions/blocks.

## Control Flow
Dialect initialization registers generated affine ops, attaches the affine inliner, and promises value-bounds interfaces for selected ops. Parsing and printing helpers enforce the dialect's standard operand layout: dimensions first, then symbols. Verification paths check type, map arity, memref rank, region shape, reduction legality, loop-carried value arity, and affine dimension/symbol legality in the surrounding affine scope.

Canonicalization is centered on composing producer `affine.apply` maps into consumer maps, promoting valid symbols out of dimension positions, legalizing demoted dimensions, pruning unused operands, deduplicating operands, folding constant symbols into maps, and simplifying maps. `AffineForOp` folds constant bounds, detects trivial trip counts, removes empty loop results where possible, and exposes region-branch behavior. `AffineIfOp` composes affine conditions and has patterns for trivial true/false sets and dead else blocks. Memory ops share indexing verification and canonicalization, while loads additionally fold reads from constant memref globals. Parallel loops flatten grouped min/max bounds into maps plus group-size attributes, verify reduction/result compatibility, and canonicalize bound maps through `AffineValueMap`.

The index operations convert between linear and multi-dimensional indices. `AffineDelinearizeIndexOp` verifies static/dynamic basis consistency, folds constant linear indices, drops unit extents, and cancels inverse `affine.linearize_index` tails when disjointness proves in-bounds behavior. `AffineLinearizeIndexOp` folds trivial cases, computes static products, drops leading zero and unit components, and merges runs of delinearize results back into compact linearization forms.

## Dependencies
- Affine public headers: `AffineOps.h` and `AffineValueMap.h`.
- MLIR core IR facilities: affine expressions/maps, integer sets, parser/printer support, pattern rewriting, operation definitions, values, symbol tables, and IR mapping.
- Dialect dependencies: `memref` for memory types/casts/globals, `ub` for poison constants, and `arith` for constants and atomic reduction kinds.
- Interface dependencies: shaped dim operations, memory effects, loop-like behavior, value bounds, region branch behavior, and generated TableGen op/dialect includes.
- LLVM support utilities: `TypeSwitch`, `SmallBitVector`, `SmallVectorExtras`, signed division helpers, debug logging, and STL adapters.

## Integration Points
- This file is compiled into the `MLIRAffineDialect` library and supplies the runtime implementation behind TableGen-generated affine op declarations.
- Canonicalization APIs are used by passes and builders that want composed affine maps without manually walking `affine.apply` chains.
- Valid dimension/symbol checks define what other dialects may feed into affine maps, especially `memref.dim`, `memref.view`, `memref.subview`, `memref.alloc`, constants, pure symbolic expressions, affine induction variables, and affine index transforms.
- Memory operations integrate with `memref::foldMemRefCast` and constant `memref.global` folding.
- Loop and region interfaces expose affine loops and conditionals to generic region, loop, speculation, and data-flow analyses.
- Index linearization/delinearization canonicalizations support downstream simplification for layout, tiling, and shape/index computations.

## Risks
- Dimension/symbol legality is scope-sensitive; inlining or moving affine ops can silently become invalid unless the inliner legality checks are kept aligned with verifier rules.
- Composition mutates maps and operand lists in place, using null placeholders while replacing expressions; incorrect pruning could desynchronize operand positions from affine dim/symbol positions.
- Some simplifications rely on constant loop bounds, positive divisors, static basis values, or disjointness assertions; applying them without those preconditions would change semantics.
- `AffineMinOp` composition through value-bounds checks is intentionally more expensive and depends on `ValueBoundsConstraintSet` proving positivity.
- Folding global memref loads assumes constant maps and valid constant indices; malformed or out-of-range constants would be exposed by verifier/tests elsewhere.
- `AffineParallelOp` stores grouped bounds as flattened maps plus group tensors, so parser, printer, verifier, and setters must preserve group/map consistency.

## Test/build signals
- Build coverage comes from the `MLIRAffineDialect` CMake target and generated `MLIRAffineOpsIncGen`/`AffineOps.cpp.inc` files.
- Useful tests should exercise `mlir-opt` parsing/printing round trips for affine apply/for/if/parallel, DMA, prefetch, vector memory ops, and linearize/delinearize forms.
- Canonicalization tests should cover affine.apply composition, dim/symbol promotion/legalization, duplicate operand pruning, min/max dedup/merge/order, loop-bound folding, constant-trip-count loops, and inverse linearize/delinearize rewrites.
- Verifier tests should include invalid map arity, non-index operands, invalid symbol scope, memref-rank mismatches, reduction/result type mismatches, non-positive basis elements, and inconsistent dynamic basis markers.
- Folding tests should include poison-aware affine.apply folding, constant global load folding, memref.cast folding, min/max constant folding, and constant linearize/delinearize arithmetic.

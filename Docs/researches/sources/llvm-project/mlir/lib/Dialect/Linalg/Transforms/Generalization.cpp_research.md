# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Generalization.cpp

## Purpose
This file converts named Linalg ops into equivalent `linalg.generic` ops. Generalization preserves indexing maps, iterator types, inputs, outputs, result types, region body, and discardable attributes while removing the named-op identity.

## Important APIs/data structures
The key public API is `mlir::linalg::generalizeNamedOp(RewriterBase &, LinalgOp)`. `generalizeNamedOpPrecondition` rejects existing `GenericOp`s and named ops without exactly one region. Pattern population is exposed through `populateLinalgNamedOpsGeneralizationPatterns`. The pass is `LinalgGeneralizeNamedOpsPass`.

The implementation uses `LinalgOp`, `GenericOp`, affine indexing maps, `utils::IteratorType`, region inlining, and discardable attribute dictionaries.

## Control Flow
The rewrite checks preconditions, collects DPS inputs and inits, copies indexing maps and iterator types, computes tensor result types from outputs for pure tensor semantics, creates a `GenericOp`, inlines the named op region into the generic region, copies discardable attrs, and replaces the named op with the generic results.

The pass simply populates `LinalgGeneralizationPattern` and applies it greedily to the operation.

## Dependencies
The file depends on Linalg passes, Linalg IR, Linalg transform declarations, affine maps, builders, pattern matching, and greedy rewrite driver.

## Integration Points
Generalization is a core bridge from named structured ops to generic transformations. It is used by morphing flows and by passes that operate only on `linalg.generic`, such as many fusion and cleanup patterns.

## Risks
Ops with zero regions are rejected with a TODO noting they would need explicit region builders. The rewrite assumes all named ops that pass have one region that can be inlined directly. Semantic attributes are not copied wholesale; only discardable attributes are preserved separately while the generic op is rebuilt from interface data.

## Test/build signals
Tests should check named tensor and buffer ops with regions, result replacement, region body preservation, iterator/indexing map preservation, and discardable attribute retention. Negative tests should include existing `linalg.generic` and named/category ops without inlineable regions.

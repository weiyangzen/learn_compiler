# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/SimplifyAffineStructures.cpp

## Purpose
This file implements a pass that simplifies affine maps and integer sets stored as operation attributes, then canonicalizes selected affine operations. It is a broad cleanup pass for affine structures in a function.

## Important APIs/data structures
`SimplifyAffineStructures` derives from `SimplifyAffineStructuresBase`. It has a templated `simplifyAndUpdateAttribute` helper and a `DenseMap<Attribute, Attribute>` cache of simplified attributes. It simplifies `IntegerSet` through `simplifyIntegerSet` and `AffineMap` through `MutableAffineMap::simplify`.

## Control Flow
`runOnOperation` clears the simplification cache, builds canonicalization patterns for `AffineApplyOp`, `AffineForOp`, and `AffineIfOp`, then walks every operation. For each affine map or integer set attribute, it computes or reuses a simplified attribute and updates the op if simplification changed it. Affine apply/for/if operations are collected and then greedily canonicalized with strict existing-and-new-op rewriting.

## Dependencies
The pass depends on affine analysis utilities, affine IR, affine utils, func ops, integer sets, and the greedy rewrite driver. Pass definitions come from `Passes.h.inc`.

## Integration Points
`createSimplifyAffineStructuresPass` exposes this cleanup pass for `func::FuncOp` pipelines. It is useful before and after affine transformations that may introduce complex maps, sets, or canonicalizable affine operations.

## Risks
Only attributes of type `AffineMapAttr` and `IntegerSetAttr` are simplified. The cache keys by attribute identity/value and avoids recomputing repeated structures. The comment mentions memref layout simplification historically, but the current implementation only updates affine map/integer set attributes and affine op canonicalizations.

## Test/build signals
Tests should cover simplification of repeated affine map attributes, integer set simplification, affine apply/for/if canonicalization after attribute updates, no-op behavior for already simplified attributes, and strict greedy rewriting. Build signals require affine utils and greedy rewriting.

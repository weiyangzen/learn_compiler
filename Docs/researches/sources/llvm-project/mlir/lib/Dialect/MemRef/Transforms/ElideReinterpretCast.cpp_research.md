# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/Transforms/ElideReinterpretCast.cpp

## Purpose

This file implements patterns and a pass that eliminate selected `memref.reinterpret_cast` uses by rewriting scalar copies and rank-only load views into direct MemRef load/store operations. It handles narrow, statically recognizable reinterpret casts rather than arbitrary layout reinterpretation.

## Important APIs/data structures

- `isScalarSlice` recognizes reinterpret casts whose result is a scalar-shaped view into an identity-layout memref with one non-unit dimension.
- `CopyToScalarLoadAndStore` rewrites `memref.copy` into a scalar `memref.load` from the source and `memref.store` into the original destination.
- `ShapeInfoFor1DMemRef` records whether a memref is all ones or has one boundary non-unit dimension.
- `getShapeInfoFor1DMemRef`, `hasStaticZeroOffset`, `isConstantIndexExplicitlyOutOfBounds`, and `isPureRankExpansionOrCollapsingRC` implement the legality checks for rank-only reinterpret casts.
- `RewriteLoadFromReinterpretCast` maps load indices through pure rank expansion/collapse reinterpret casts.
- `ElideReinterpretCastPass` uses dialect conversion with dynamic legality.
- `populateElideReinterpretCastPatterns` registers the two rewrite patterns.

## Control Flow

The copy rewrite matches `memref.copy` where the target is a scalar-slice reinterpret cast. It computes all-zero load indices for the scalar source, maps the reinterpret offset to either the leading or trailing non-unit destination dimension, erases the reinterpret cast if it has only that use, emits a load and store, and erases the copy.

The load rewrite matches a load from a reinterpret cast that is a pure rank expansion or collapse around a single logical dimension. It requires static zero offset, static sizes/strides, and shapes with at most one boundary non-unit dimension. For expansion, it drops indices corresponding to unit dimensions. For collapse, it reinserts zero indices for the unit dimensions. It then replaces the original load with a load from the reinterpret-cast source.

The pass marks `memref.copy` and `memref.load` dynamically legal unless they match these targeted illegal forms. It marks Arith and MemRef dialects legal and applies partial conversion.

## Dependencies

The file depends on Arith IR/transforms/utilities, MemRef IR and transform declarations, MLIR matchers, type utilities, dialect conversion, and LLVM `Repeated`. It uses generated pass declarations from `Passes.h.inc`.

## Integration Points

The public registration function can be used independently by pattern pipelines. The pass entry is generated from MemRef pass definitions and is part of the MemRef transforms library. The rewrites produce only Arith constants and MemRef load/store operations, so they integrate with later canonicalization and lowering.

## Risks

The legality checks are intentionally restrictive. They reject non-identity source layouts for scalar slices, dynamic reinterpret metadata for rank-only loads, non-zero offsets, and shapes with multiple non-unit dimensions. The load pattern asserts index in-bounds for constant indices; dynamic indices are treated as analyzable enough to proceed. Erasing the reinterpret cast before replacing the user is safe only under the checked single-use condition.

## Test/build signals

Tests should include scalar copy-to-load/store rewrites for leading and trailing non-unit dimensions, rank expansion and collapse load rewrites, all-ones rank cases, and negative cases with dynamic offsets, non-zero offsets, multiple non-unit dimensions, non-identity layouts, dynamic sizes/strides, and unrelated reinterpret casts. Pass tests should verify partial conversion success and dynamic legality behavior.

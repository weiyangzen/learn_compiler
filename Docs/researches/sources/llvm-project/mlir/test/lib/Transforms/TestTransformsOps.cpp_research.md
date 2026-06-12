# Research: sources/llvm-project/mlir/test/lib/Transforms/TestTransformsOps.cpp

## Purpose
Implements test transform dialect operations declared in `TestTransformsOps.td` and registers their extension.

## Important APIs/Data Structures
Implements `TestMoveOperandDeps::apply`, `TestMoveValueDefns::apply`, `TestMakeComposedFoldedAffineApply::applyToOne`, and `TestTransformsDialectExtension`.
Local definitions observed: `TestTransformsDialectExtension`.

## Control Flow
Move operations resolve payload handles from `TransformState`, call dependency-moving utilities, and emit listener match-failure remarks on failure. The affine transform composes/folds an `affine.apply`, materializes constants when needed, replaces the original op, and returns the defining op handle.

## Dependencies
Depends on Affine, Transform dialect interfaces, static value utilities, generated op declarations/definitions, and region dependency utilities.
Includes/imports observed: `mlir/Dialect/Affine/IR/AffineOps.h`; `mlir/Dialect/Transform/IR/TransformDialect.h`; `mlir/Dialect/Transform/Interfaces/TransformInterfaces.h`; `mlir/Dialect/Utils/StaticValueUtils.h`; `mlir/IR/OpDefinition.h`; `mlir/Transforms/RegionUtils.h`; `TestTransformsOps.h.inc`; `TestTransformsOps.cpp.inc`; ....

## Integration Points
`registerTestTransformsTransformDialectExtension` adds these ops to a dialect registry; CMake generates the `.inc` files from the sibling TableGen file.

## Risks
Payload handle resolution assumes nonempty handle sets; listener casts assume an `ErrorCheckingTrackingListener` is installed.

## Test/Build Signals
Build signals are generated `TestTransformsOps.h.inc/cpp.inc`; runtime tests exercise transform scripts that call the test ops.

Source length: 114 lines.

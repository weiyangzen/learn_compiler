# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/TransformOps/AffineTransformOps.h

## Purpose
Provides the C++ include wrapper for generated Affine Transform dialect extension operations and registration.

## Important APIs/data structures
Generated op classes are included from `AffineTransformOps.h.inc`. The manual API `registerTransformDialectExtension(DialectRegistry &registry)` registers Affine transform operations with a dialect registry.

## Control flow
Tools include this header and call the registration function so transform scripts can use Affine-specific transform ops.

## Dependencies
Includes bytecode op interface, Transform dialect types/interfaces, and op implementation support. Forward-declares `func::FuncOp` and `affine::AffineForOp`.

## Integration points
Connects Affine transformations to MLIR's Transform dialect infrastructure, including bytecode serialization and transform-handle semantics.

## Risks
Generated declarations must match the TableGen definitions and implementation files. Forgetting to register the extension leaves transform ops unavailable to parsers/pipelines.

## Test/build signals
Build should generate `AffineTransformOps.h.inc`; transform dialect tests should parse and apply Affine transform ops after registry extension registration.

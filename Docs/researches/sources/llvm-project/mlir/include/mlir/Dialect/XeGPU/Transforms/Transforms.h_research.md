# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/Transforms/Transforms.h

## Purpose

`Transforms.h` declares reusable XeGPU rewrite pattern population APIs and unrolling options used by pass implementations.

## Important APIs and Data Structures

`UnrollOptions` carries callback types for operation filtering, native target shape selection, and unrolled type construction. Pattern population APIs include peephole optimizer, array length optimization, subgroup distribution, move-function-body-to-warp, workgroup-to-subgroup distribution, subgroup-to-workitem type conversions, subgroup-to-workitem conversion legality/patterns, and generic XeGPU unroll patterns.

## Control Flow

Pass implementations create a `RewritePatternSet`, call these population functions, and apply greedy rewrites or dialect conversion. Unrolling uses callbacks to determine eligible operations, compute tile shapes, pack operands into slices/casts, clone operations per tile, and unpack results.

## Dependencies

It depends on MLIR builders, operations, dialect conversion, `RewritePatternSet`, `TypeConverter`, `ConversionTarget`, LLVM containers, and standard functional/optional utilities.

## Integration Points

The header connects pass declarations from `Passes.td` to concrete rewrite libraries. It also provides common transformation hooks for external users who want the same XeGPU rewrites outside the stock passes.

## Risks

Callbacks must preserve type and shape invariants. Unroll packing/unpacking with vectors and tensor descriptors is sensitive to slice shape, result ordering, and `BuiltinUnrealizedCastOp` cleanup. Conversion legality must match all emitted replacement ops.

## Test/Build Signals

Build signals include pass implementation compilation against these signatures. Test signals include focused rewrite tests for each population function, conversion legality tests, and unroll tests covering vector results, tensor descriptor results, single-result mode, and rejected unsupported shapes.

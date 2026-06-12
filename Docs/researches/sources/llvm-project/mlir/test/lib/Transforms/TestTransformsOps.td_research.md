# Research: sources/llvm-project/mlir/test/lib/Transforms/TestTransformsOps.td

## Purpose
Declares transform dialect test operations used by `TestTransformsOps.cpp`.

## Important APIs/Data Structures
Defines `TestMoveOperandDeps`, `TestMoveValueDefns`, and `TestMakeComposedFoldedAffineApply` with transform traits, memory effects, handle/value arguments, assembly formats, and an extra C++ declaration for `applyToOne`.
Local definitions observed: `TestMoveOperandDeps`; `TestMoveValueDefns`; `TestMakeComposedFoldedAffineApply`.

## Control Flow
TableGen emits op declarations and definitions; the C++ file supplies the transform bodies and extension registration.

## Dependencies
Includes Transform dialect, transform interfaces/types, side-effect interfaces, and OpBase definitions.

## Integration Points
Consumed by `mlir_tablegen` in the transform test CMake file to produce `TestTransformsOps.h.inc` and `TestTransformsOps.cpp.inc`.

## Risks
Assembly formats and C++ method signatures must stay synchronized with the implementation file.

## Test/Build Signals
Build validation comes from TableGen generation; transform dialect lit tests validate parsing and application.

Source length: 92 lines.

# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/Transforms/Passes.h

## Purpose
Declares public C++ entry points for TOSA transform passes and reusable rewrite population helpers.

## Important APIs/Data Structures
The file includes generated pass declarations and registration through `GEN_PASS_DECL` and `GEN_PASS_REGISTRATION` around `Passes.h.inc`. It declares rewrite population functions for transpose-conv decomposition, depthwise decomposition, constant reciprocal folding, constant transpose folding, and constant reduction. It also declares `populateTosaTypeConversion`, `createTosaTestQuantUtilAPIPass`, and `createTosaInputShapePass`.

## Control Flow
There is no implementation flow in the header. Consumers include it to construct passes, register generated pass pipelines, or populate rewrite sets. Generated macros expand to pass option structures, pass factory declarations, and registration helpers.

## Dependencies
Depends on tensor dialect declarations, TOSA ops, MLIR pass infrastructure, `TypeConverter`, `RewritePatternSet`, and generated `Passes.h.inc`.

## Integration Points
Transformation libraries implement these declarations. Conversion pipelines call the populate functions to add selected patterns. Tools and libraries call generated registration to expose TOSA passes by command-line names from `Passes.td`.

## Risks
Function signatures are public API inside MLIR. Changing them can break downstream conversions and tests. The include order matters because generated declarations require surrounding namespace and macro setup. Pass factories must stay synchronized with `Passes.td` constructors.

## Test/Build Signals
Compile failures in TOSA transform libraries or users indicate declaration/definition drift. Runtime signals include `mlir-opt` recognizing generated TOSA pass names and tests exercising selective pattern population and pass construction.

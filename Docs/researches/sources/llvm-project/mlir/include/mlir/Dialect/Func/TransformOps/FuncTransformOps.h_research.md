# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/TransformOps/FuncTransformOps.h

## Purpose
Declares generated Transform dialect operations for function-oriented transformations.

## Important APIs/Data Structures
The header includes transform dialect attributes, types, interfaces, side-effect interfaces, and generated classes through `FuncTransformOps.h.inc`.

## Control Flow
There is no local algorithm. Runtime behavior is supplied by generated op classes plus implementation files for transform interfaces.

## Dependencies
Depends on Transform dialect core headers, transform interfaces, side-effect interfaces, and generated Func transform op includes.

## Integration Points
Included by transform extension implementations and tools that parse or create `transform.func.*` operations.

## Risks
Generated interfaces must match implementation methods. Missing registration of the containing extension can make these ops unavailable in transform scripts.

## Test/Build Signals
Build signals are successful generated include use. Tests should parse and apply Func transform ops such as signature replacement and cast-and-call.

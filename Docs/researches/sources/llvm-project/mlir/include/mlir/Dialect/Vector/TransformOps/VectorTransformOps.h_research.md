# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/TransformOps/VectorTransformOps.h

## Purpose
`VectorTransformOps.h` exposes generated Vector transform dialect operations and declares registration/options for the Vector transform extension.

## Important APIs/Data Structures
The header includes transform interfaces, Vector rewrite patterns, Vector transforms, and op implementation support, then includes generated `VectorTransformOps.h.inc`. It declares `registerTransformDialectExtension`.

`LowerVectorsOptions` extends `VectorTransformsOptions` and sets defaults for contract lowering, multi-reduction lowering, transpose lowering, and transfer splitting. It provides chainable setters returning `LowerVectorsOptions &`, plus `transposeAVX2Lowering` and `unrollVectorTransfers` booleans with setters.

## Control Flow
Clients include this header to access generated transform op classes and to register the dialect extension in a `DialectRegistry`. `LowerVectorsOptions` initializes default lowering choices in its constructor, then callers can override specific strategies through chained setters.

## Dependencies
The header depends on the Transform dialect interfaces, Vector rewrite/lowering option types, and generated transform op declarations. It forward-declares `DialectRegistry`, `VectorOp`, and `LowerVectorsOptions`-related types.

## Integration Points
Transform dialect scripts use generated operations from `VectorTransformOps.td`. Passes or tools call `registerTransformDialectExtension` to make these operations available. `LowerVectorsOptions` bridges transform op attributes to lower-vector rewrite pattern configuration.

## Risks
Defaults in `LowerVectorsOptions` must stay synchronized with defaults in `VectorTransformOps.td`; the file comments explicitly call this out. Divergence would make programmatic and transform-dialect lowering behave differently.

## Test/Build Signals
Build signals include successful inclusion of generated transform op declarations and Vector transform option types. Transform dialect tests should verify registration, parsing, and option-driven pattern population.

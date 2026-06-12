# Research: sources/llvm-project/mlir/include/mlir/Dialect/DLTI/TransformOps/DLTITransformOps.h

## Purpose
Declares DLTI transform-dialect operation classes and the extension registration function.

## Important APIs/Data Structures
Important APIs are `mlir::dlti::registerTransformDialectExtension(DialectRegistry &registry)` and generated op classes included through `DLTITransformOps.h.inc`, including the transform `QueryOp`.

## Control Flow
Clients register the extension with a dialect registry; generated transform ops then become available in transform scripts and can query DLTI metadata from payload operations.

## Dependencies
Depends on Transform dialect attributes, types, and interfaces, plus a forward declaration of `DialectRegistry`.

## Integration Points
Integrated by tools that enable Transform dialect extensions and by implementations of DLTI query transforms.

## Risks
If the extension is not registered, transform scripts using `transform.dlti.query` will not parse. Generated op definitions must match the transform interfaces promised in TableGen.

## Test/Build Signals
Build signals are generated include availability and extension compilation. Tests should parse and execute DLTI transform query ops after registry registration.

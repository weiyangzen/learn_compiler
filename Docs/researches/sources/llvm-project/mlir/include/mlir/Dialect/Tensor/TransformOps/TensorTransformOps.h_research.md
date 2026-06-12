# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/TransformOps/TensorTransformOps.h

## Purpose
This header exposes Tensor dialect transform operations to C++ users and declares registration hooks for the Tensor transform dialect extension and related external models.

## Important APIs and Data Structures
The public functions are `registerTransformDialectExtension(DialectRegistry &registry)` and `registerFindPayloadReplacementOpInterfaceExternalModels(DialectRegistry &registry)`. The header includes transform types/interfaces, op implementation support, and pattern matching support, then includes generated op classes from `TensorTransformOps.h.inc`.

## Control Flow
Compiler setup registers the extension into a `DialectRegistry`. Once loaded, transform dialect scripts can instantiate Tensor-specific transform ops declared in the generated include. Payload replacement external models are registered separately for transform infrastructure that tracks replacement payload operations.

## Dependencies
Dependencies include `TransformTypes.h`, `TransformInterfaces.h`, `OpImplementation.h`, `PatternMatch.h`, and generated TableGen output. The registration APIs depend only on `DialectRegistry` at the interface boundary.

## Integration Points
This header is included by transform dialect extension implementations and clients that need Tensor transform op C++ classes. It bridges TableGen declarations in `TensorTransformOps.td` with C++ registration and transform application code.

## Risks
If generated include files are stale or the incgen target is not built first, this header fails to compile. If registration is omitted, transform scripts using Tensor transform ops will parse or apply incorrectly depending on the loading path.

## Test and Build Signals
Build signals include successful inclusion of `TensorTransformOps.h.inc` and registration into an MLIR context. Test signals should include parsing Tensor transform ops and applying them to Tensor payload IR.

# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/DebugExtension/DebugExtension.h

## Purpose
Declares the registration entry point for the debug extension of the MLIR Transform dialect.

## Important APIs/Data Structures
The single public API is `mlir::transform::registerDebugExtension(DialectRegistry &dialectRegistry)`. It takes a `DialectRegistry` by reference and registers extension support there.

## Control Flow
The header contains only a declaration. Runtime flow is implemented elsewhere: callers pass a registry, the implementation registers the extension, and the extension is applied when the Transform dialect is loaded.

## Dependencies
It forward-declares `mlir::DialectRegistry` and uses the `mlir::transform` namespace. No heavyweight MLIR headers are included.

## Integration Points
Tools or libraries that want debug transform ops include this header and call `registerDebugExtension`. The registered extension makes operations from `DebugExtensionOps.td` available to transform scripts.

## Risks
Forgetting to register the extension means transform scripts using debug ops will fail to parse or verify. Keeping this header light avoids unnecessary include churn; adding heavy includes here would broaden rebuild impact.

## Test/Build Signals
Compile signals are minimal. Behavioral signals include tools parsing `transform.debug.*` operations after registering the extension and failing cleanly when the extension is not registered.

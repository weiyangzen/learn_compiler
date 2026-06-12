# Research: sources/llvm-project/mlir/lib/Dialect/Transform/DebugExtension/DebugExtension.cpp

## Purpose
Registers the Transform dialect debug extension. The extension contributes debug operations used to inspect or emit diagnostics from transform scripts.

## Important APIs/data structures
- `DebugExtension` derives from `transform::TransformDialectExtension<DebugExtension>`.
- `MLIR_DEFINE_EXPLICIT_INTERNAL_INLINE_TYPE_ID` gives the extension a type ID.
- `init` calls `registerTransformOps` with the generated debug op list.
- `registerDebugExtension` adds the extension to a `DialectRegistry`.

## Control Flow
When the extension is loaded, `init` expands the generated op list and registers those ops with the Transform dialect extension mechanism. External callers register it by passing a dialect registry to `mlir::transform::registerDebugExtension`.

## Dependencies
Depends on debug extension headers, generated debug op list, `TransformDialect`, and `DialectRegistry`.

## Integration Points
Used by tools/tests that want debug transform operations available alongside the Transform dialect. The extension model lets these ops live outside the core dialect library while still being registered as transform ops.

## Risks
The generated op list must match implementations in `DebugExtensionOps.cpp`. If the extension is not registered in a tool's registry, parsing transform scripts that use debug ops will fail.

## Test/build signals
Build should compile with generated debug op includes. Runtime tests should register the extension and parse/apply scripts containing debug extension ops.

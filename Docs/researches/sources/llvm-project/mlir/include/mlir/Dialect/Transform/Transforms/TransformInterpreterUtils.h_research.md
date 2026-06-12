# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/Transforms/TransformInterpreterUtils.h

## Purpose
Declares helper APIs for loading transform modules/libraries and applying named transform sequences to payload IR.

## Important APIs/data structures
Utilities include `expandPathsToMLIRFiles`, `parseTransformModuleFromFile`, `assembleTransformLibraryFromPaths`, `getPreloadedTransformModule`, and `findTransformEntryPoint`. Public helpers `applyTransformNamedSequence` apply a transform root to payload using either a payload operation or explicit ragged bindings.

## Control flow
Library flow expands files/directories, parses modules, merges/links definitions, finds an entry point, and calls Transform interpreter APIs. Application flow optionally links a transform module into the IR containing the transform root, then applies it with supplied `TransformOptions`.

## Dependencies
Depends on Transform dialect, Transform interfaces, `Pass.h`, MLIR support, `ModuleOp`, `Operation`, `Region`, `OwningOpRef`, and `RaggedArray<MappedValue>`.

## Integration points
Used by `transform-interpreter` and `transform-preload-library` pass implementations and by standalone clients that want to run named sequences programmatically.

## Risks
Directory expansion accepts only regular `.mlir` files or directories; unexpected paths fail. Entry point lookup precedence between payload root and module must be understood. Linking external named sequences can fail on symbol conflicts or recursion.

## Test/build signals
Tests should cover file/directory expansion, parse failures, library assembly, preloaded module lookup, entry point selection, and application with explicit extra bindings.

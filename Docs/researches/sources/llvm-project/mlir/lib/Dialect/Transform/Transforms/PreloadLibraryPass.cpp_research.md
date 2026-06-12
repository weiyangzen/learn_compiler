# Research: sources/llvm-project/mlir/lib/Dialect/Transform/Transforms/PreloadLibraryPass.cpp

## Purpose
Implements a pass that preloads transform library files into the `TransformDialect` library module for later interpreter use.

## Important APIs/data structures
`PreloadLibraryPass` derives from the generated `PreloadLibraryPassBase`. It uses `transform::detail::assembleTransformLibraryFromPaths` to parse and merge transform modules, then `TransformDialect::loadIntoLibraryModule` to store the merged module in the dialect.

## Control Flow
`runOnOperation` builds an `OwningOpRef<ModuleOp>` from configured transform library paths. Assembly failure signals pass failure. On success, the pass loads the merged module into the transform dialect; loading failure also signals pass failure.

## Dependencies
Depends on transform dialect IR, generated pass declarations, and transform interpreter utility functions for path expansion, parsing, and symbol merging.

## Integration Points
Used before `InterpreterPass` when transform named sequences live in external `.mlir` libraries rather than inside the payload IR.

## Risks
The pass stores the library module in dialect state, so context ownership and repeated loading behavior matter. Bad paths, parse errors, symbol conflicts, or invalid transform modules cause pass failure.

## Test/build signals
Tests should cover file and directory library inputs, invalid paths, merge conflicts, and successful subsequent lookup by the interpreter. Build coverage is included in `MLIRTransformDialectTransforms`.

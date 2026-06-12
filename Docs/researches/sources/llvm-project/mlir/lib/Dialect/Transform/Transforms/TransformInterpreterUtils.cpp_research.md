# Research: sources/llvm-project/mlir/lib/Dialect/Transform/Transforms/TransformInterpreterUtils.cpp

## Purpose
Provides shared utility functions for loading transform modules, locating transform entry points, assembling transform libraries, and invoking named transform sequences.

## Important APIs/data structures
Key APIs include `expandPathsToMLIRFiles`, `parseTransformModuleFromFile`, `getPreloadedTransformModule`, `findTransformEntryPoint`, `assembleTransformLibraryFromPaths`, and overloads of `applyTransformNamedSequence`. The implementation uses `OwningOpRef<ModuleOp>`, `RaggedArray<MappedValue>`, `TransformOpInterface`, and `TransformOptions`.

## Control Flow
Path expansion accepts regular files or directories containing `.mlir` files. Parsing opens files into a source manager, parses a `ModuleOp`, and verifies it. Library assembly parses all files and merges symbols into a synthetic `__transform` module with `transform.with_named_sequence`. Entry-point lookup first checks direct regions, then recursively walks nested `NamedSequenceOp`s. Application validates root bindings, merges an external transform module into the nearest symbol table when needed, and calls `applyTransforms`.

## Dependencies
Depends on transform dialect ops/interfaces, transform IR utilities, parser/verifier support, file utilities, LLVM filesystem APIs, and symbol-table merge helpers.

## Integration Points
Backs both the preload-library pass and the interpreter pass. It is the main bridge between external transform libraries and runtime application to payload IR.

## Risks
Directory expansion is shallow and only accepts `.mlir` regular or symlink files. Symbol merging may fail on conflicts. `applyTransformNamedSequence` requires exactly one operation bound to the first argument.

## Test/build signals
Tests should cover path expansion, invalid file kinds, parse/verify failure, direct versus recursive entry lookup, external module merging, and malformed root bindings. Debug output is gated by `transform-dialect-interpreter-utils`.

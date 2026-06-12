# Research: sources/llvm-project/mlir/test/lib/Dialect/Transform/TestTransformDialectExtension.h

## Purpose
This header exposes generated declarations for the Transform dialect test extension and declares its registry hook.

## Important APIs/Data Structures
It includes generated type, attribute, and operation declaration files: `TestTransformDialectExtensionTypes.h.inc`, `TestTransformDialectExtensionAttrs.h.inc`, and `TestTransformDialectExtension.h.inc`.

## Control Flow
The header has no runtime control flow. Its role is to make generated classes available to implementation files and registration code.

## Dependencies
It depends on bytecode op interfaces, PDL types, Transform dialect types, match/transform interfaces, and MLIR op implementation support.

## Integration Points
`TestTransformDialectExtension.cpp` includes this header to implement generated methods. External test registration code calls `test::registerTestTransformDialectExtension`.

## Risks
Generated include ordering matters because op declarations refer to generated attrs/types and transform interfaces. CMake must generate all included files before compilation.

## Test and Build Signals
Build signal is successful inclusion and compilation after TableGen. Runtime tests depend on the declared registration function being linked into test tools.

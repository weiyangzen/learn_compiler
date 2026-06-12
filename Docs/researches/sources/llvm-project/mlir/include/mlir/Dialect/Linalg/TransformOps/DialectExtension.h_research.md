# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/TransformOps/DialectExtension.h

## Purpose
This header declares the registration hook for the Linalg extension to the Transform dialect.

## Important APIs/Data Structures
The public API is `mlir::linalg::registerTransformDialectExtension(DialectRegistry &registry)`. The only directly referenced type is the forward-declared `DialectRegistry`.

## Control Flow
There is no implementation here. Clients call the function during registry setup; the implementation registers transform dialect extension pieces for Linalg-specific transform and match operations.

## Dependencies
The header has minimal dependencies and relies on the implementation to include concrete transform dialect and Linalg headers. It is coupled to the generated transform op declarations in the same directory.

## Integration Points
This entry point is used by tools or libraries that need Transform dialect scripts to recognize Linalg-specific transform ops. It connects the transform dialect registry to Linalg transform op classes and likely to generated parsers/printers.

## Risks
Missing this registration produces transform IR parse or execution failures for Linalg-specific ops even when the core Transform dialect is loaded. Because the header has no include guard in the visible source, duplicate declarations are harmless in normal inclusion patterns but adding definitions here would be risky.

## Test/Build Signals
Compilation verifies signature consistency. Runtime tests should parse and run transform IR containing Linalg transform ops after registering this extension.

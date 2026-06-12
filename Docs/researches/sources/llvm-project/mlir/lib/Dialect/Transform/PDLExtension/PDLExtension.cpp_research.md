# Research: sources/llvm-project/mlir/lib/Dialect/Transform/PDLExtension/PDLExtension.cpp

## Purpose
This file registers the PDL extension for the Transform dialect and makes PDL operation types usable as transform handles.

## Important APIs/data structures
- `PDLOperationTypeTransformHandleTypeInterfaceImpl` attaches `TransformHandleTypeInterface` behavior to `pdl::OperationType`.
- Internal `PDLExtension` derives from `transform::TransformDialectExtension<PDLExtension>`.
- `init()` registers generated transform ops, initializes `PDLMatchHooks`, declares PDL dependencies, declares PDLInterp as generated, and attaches the external type interface.
- `transform::registerPDLExtension(DialectRegistry &)` exposes extension registration.

## Control flow
When the extension initializes, it registers generated PDL transform ops, installs a dialect extra-data initializer for PDL match hooks, declares that the PDL dialect is required, declares that PDLInterp may be generated during application, and adds a custom initialization step that attaches the transform handle interface to `pdl::OperationType`.

## Dependencies
The file depends on PDL IR/types, PDLInterp IR, the Transform dialect, PDL extension op declarations, generated op list include, and dialect registry support.

## Integration points
The external model lets generic Transform dialect machinery treat `pdl::OperationType` as an operation handle type. `PDLMatchHooks` extra data is consumed by `PDLExtensionOps.cpp` when compiling PDL patterns.

## Risks
- The PDL operation type accepts any payload operation, so actual narrowing is provided by PDL patterns rather than the handle type.
- The custom initialization step must run after the PDL dialect is available; registration order matters through the dialect extension mechanism.
- Consumers must register this extension explicitly.

## Test/build signals
Tests should confirm that PDL operation handles verify as transform handles, extension ops parse after registration, and PDLInterp is available when patterns are applied. Build signals include generated PDL extension ops and PDL/PDLInterp libraries.

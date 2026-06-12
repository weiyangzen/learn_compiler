# Research: sources/llvm-project/mlir/lib/Dialect/Transform/IRDLExtension/IRDLExtension.cpp

## Purpose
This file registers the IRDL extension with the Transform dialect. The extension adds IRDL-backed transform operations and declares the IRDL dialect as a dependency.

## Important APIs/data structures
- Defines an internal `IRDLExtension` class deriving from `transform::TransformDialectExtension<IRDLExtension>`.
- `init()` registers generated transform operations from `IRDLExtensionOps.cpp.inc`.
- `declareDependentDialect<irdl::IRDLDialect>()` ensures IRDL is available when the extension is loaded.
- `registerIRDLExtension(DialectRegistry &)` adds the extension to a dialect registry.

## Control flow
- Construction/initialization of the extension registers all generated IRDL extension ops.
- Dialect registry clients call `mlir::transform::registerIRDLExtension`, which installs the extension factory into the registry.

## Dependencies
- Transform dialect extension API.
- IRDL dialect header.
- IRDL extension op declarations.
- MLIR dialect registry.

## Integration points
- Used by tools or passes that want Transform dialect scripts to contain IRDL-based matching operations.
- Cooperates with `IRDLExtensionOps.cpp`, which implements the registered operations.

## Risks
- The extension must be registered before parsing or interpreting IRDL extension operations.
- If the dependent IRDL dialect is not declared, extension ops that embed IRDL operations may fail to parse or verify.

## Test/build signals
- Build signal is successful compilation of `MLIRTransformDialectIRDLExtension`.
- Functional tests should register the extension and verify that IRDL-backed transform ops parse and execute.

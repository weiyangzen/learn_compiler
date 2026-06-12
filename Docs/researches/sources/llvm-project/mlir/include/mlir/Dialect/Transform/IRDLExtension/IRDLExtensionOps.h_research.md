# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IRDLExtension/IRDLExtensionOps.h

## Purpose
Provides the C++ declaration header for generated IRDL Transform dialect extension ops.

## Important APIs/data structures
Includes bytecode op interface support, `TransformDialect.h`, `TransformInterfaces.h`, and `OpDefinition.h`, then includes generated op classes through `IRDLExtensionOps.h.inc`.

## Control flow
No local control flow. The header exposes generated classes selected by `GET_OP_CLASSES`.

## Dependencies
Depends on generated TableGen output from `IRDLExtensionOps.td` and Transform dialect runtime interfaces.

## Integration points
Used by the extension implementation and any C++ code constructing or inspecting `transform.irdl.collect_matching`.

## Risks
Generated include must be present before consumers compile. Missing Transform interface includes would leave generated methods unresolved.

## Test/build signals
The main signal is successful compilation of extension sources against the generated `.inc` file. Parser/printer tests for IRDL extension ops indirectly validate this header.

# Research: sources/llvm-project/mlir/include/mlir/IR/TensorEncoding.h

## Purpose
Provides the C++ include surface for tensor encoding interfaces generated from TableGen. It is a lightweight bridge header for consumers that need tensor encoding verification hooks.

## Important APIs and Data Structures
The visible content consists of includes for `AffineMap.h`, `OpDefinition.h`, and the generated `TensorEncInterfaces.h.inc`. The concrete API is generated from `TensorEncoding.td`, centered on `VerifiableTensorEncoding`.

## Control Flow
There is no local algorithmic control flow. Including this header makes the generated interface declarations available to C++ code, and any runtime behavior is supplied by generated interface dispatch plus implementations attached to concrete attributes.

## Dependencies
Depends on MLIR affine maps and op definition support because tensor encoding validation can reason about tensor types, layouts, and operation-level diagnostics.

## Integration Points
Shaped tensor types and dialect-specific encoding attributes include this header when they need C++ access to generated tensor encoding interfaces. It integrates with ODS-generated code from `TensorEncoding.td`.

## Risks
The header is only valid when the corresponding generated `.inc` file has been produced by the build. Consumers may assume methods are declared here directly, but the public declarations actually come from TableGen output.

## Test and Build Signals
Primary build signal is successful generation and inclusion of `TensorEncInterfaces.h.inc`. Tests should instantiate or verify tensor types with encoding attributes that implement the generated interface.

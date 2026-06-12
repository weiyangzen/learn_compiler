# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Interfaces/MaskableOpInterface.h

## Purpose
`MaskableOpInterface.h` exposes the generated C++ declarations for operations that can be masked by a Vector masking operation.

## Important APIs/Data Structures
The header includes `MaskingOpInterface.h`, builtin types, op definitions, and the generated `MaskableOpInterface.h.inc`. The generated interface provides methods declared in `MaskableOpInterface.td`, including mask-status, masking-op lookup, passthru support, and expected mask type.

## Control Flow
There is no handwritten runtime logic in the header. Including it makes the generated interface available to operation classes and C++ code that wants to dyn-cast operations to `MaskableOpInterface`.

## Dependencies
It depends on the generated interface include and on `MaskingOpInterface` because default interface implementations refer to `mlir::vector::MaskingOpInterface`.

## Integration Points
Vector operations in `VectorOps.td` declare this interface to allow wrapping in `vector.mask`. Transform and lowering code can query maskable operations uniformly rather than special-casing each op.

## Risks
The include dependency on `MaskingOpInterface.h` reflects an interface relationship; changes to one interface can force rebuilds or break generated default methods. The header itself does not enforce that implementers provide meaningful expected-mask types.

## Test/Build Signals
Compilation of Vector op classes using `DeclareOpInterfaceMethods<MaskableOpInterface>` is the primary build signal. Mask verifier tests exercise the interface behavior.

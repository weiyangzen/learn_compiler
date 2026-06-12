# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/IR/AffineMemoryOpInterfaces.h

## Purpose
Provides the C++ include wrapper for generated Affine memory operation interfaces.

## Important APIs/data structures
The public interface types are generated into `AffineMemoryOpInterfaces.h.inc` from the sibling TableGen file. This wrapper includes affine maps, builtin types, and op definitions before the generated content.

## Control flow
There is no runtime flow. Including this header exposes generated interface declarations to op definitions and analyses.

## Dependencies
Depends on `mlir/IR/AffineMap.h`, builtin types, `OpDefinition.h`, and the generated `.h.inc`.

## Integration points
`AffineOps.h` includes this header so affine load/store/vector/DMA ops can implement or consume affine memory interfaces.

## Risks
The generated include must exist before compilation; CMake dependency ordering is therefore critical. Interface method behavior comes from the TableGen defaults and op-specific overrides.

## Test/build signals
Build success of `MLIRAffineMemoryOpInterfacesIncGen` and downstream compilation of Affine ops are the key signals.

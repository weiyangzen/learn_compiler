# Research: sources/llvm-project/mlir/lib/Dialect/OpenMP/Utils/CMakeLists.txt

## Purpose

This CMake file defines the `MLIROpenMPUtils` library. The library contains shared OpenMP dialect utility functions used by transform passes and potentially other OpenMP-related components.

## Important APIs and data structures

- `add_mlir_dialect_library(MLIROpenMPUtils ...)` creates the utility library target.
- The only source in this target is `Utils.cpp`.
- `ADDITIONAL_HEADER_DIRS` points to the OpenMP dialect include directory.
- Public link libraries include `MLIRIR`, `MLIRLLVMDialect`, `MLIROpenACCMPCommon`, `MLIROpenMPDialect`, and `MLIRSupport`.

## Control flow

CMake builds `Utils.cpp` into an MLIR dialect library and publishes its link dependencies to consumers. There is no runtime flow in this file, but it controls whether transform libraries can use OpenMP utility predicates without depending directly on utility implementation details.

## Dependencies

The target depends on MLIR core IR support, LLVM dialect APIs, OpenMP dialect APIs, shared OpenACC/OpenMP common code, and MLIR support utilities. These match the utility implementation, which inspects LLVM operations and OpenMP dialect structure.

## Integration points

`MLIROpenMPTransforms` links this library for stack-to-shared-memory decisions. Other OpenMP passes can link it when they need common predicates for offload contexts or allocation-use analysis.

## Risks

- As the utility library grows, missing link dependencies in this file will surface as downstream link failures.
- Keeping dependencies public exposes them transitively; moving utilities to narrower libraries may require revisiting this target.
- If generated OpenMP declarations become necessary in `Utils.cpp`, this target may need explicit generated dependencies.

## Test/build signals

The main build signal is successful compilation and linking of `MLIROpenMPUtils` and dependent targets such as `MLIROpenMPTransforms`. Behavioral tests for consumers like `StackToSharedPass` indirectly validate this target's exported utility code.

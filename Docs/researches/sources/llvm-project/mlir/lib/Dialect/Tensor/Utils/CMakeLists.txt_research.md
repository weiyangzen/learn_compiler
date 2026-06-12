# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Utils/CMakeLists.txt

## Purpose
This CMake file declares the `MLIRTensorUtils` dialect library. It builds Tensor dialect utility code and exposes the required public link dependencies to downstream MLIR targets.

## Important APIs/data structures
- `add_mlir_dialect_library(MLIRTensorUtils ...)` is the build-system entry point.
- The library compiles `Utils.cpp`.
- `ADDITIONAL_HEADER_DIRS` points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Tensor`.
- Public link libraries include Affine, Arith, ArithUtils, IR, TensorDialect, and ValueBoundsOpInterface.

## Control Flow
CMake configures one MLIR dialect utility library, assigns its source file, declares the Tensor header include directory for install/build organization, and propagates link dependencies to consumers.

## Dependencies
The declared dependencies match `Utils.cpp`: Affine for affine pad calculations, Arith utilities for value creation, core IR, Tensor dialect definitions, and ValueBounds interfaces for cast-like slice checks.

## Integration Points
Other Tensor dialect libraries or transforms can link `MLIRTensorUtils` to use utility functions implemented in `Utils.cpp`. Because the link libraries are public, consumers inherit the required MLIR components.

## Risks
If `Utils.cpp` gains new dialect or interface dependencies, this CMake target must be updated or downstream link failures can occur. Missing generated or include dependencies would surface as build errors in targets that include Tensor utility headers.

## Test/build signals
The primary signal is successful MLIR build configuration and linking of `MLIRTensorUtils`. Source-level tests for utility behavior indirectly validate that this target exposes the necessary dependencies.

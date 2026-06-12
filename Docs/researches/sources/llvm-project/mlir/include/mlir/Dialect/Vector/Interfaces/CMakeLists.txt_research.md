# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Interfaces/CMakeLists.txt

## Purpose
This CMake file registers the generated Vector dialect operation interfaces for masking support.

## Important APIs/Data Structures
It calls `add_mlir_interface(MaskableOpInterface)` and `add_mlir_interface(MaskingOpInterface)`, creating TableGen targets and generated interface include files for the two interface definitions.

## Control Flow
CMake evaluates both interface registrations. Each registration causes MLIR's interface TableGen machinery to generate C++ declarations/definitions consumed by the corresponding `.h` files.

## Dependencies
The file depends on MLIR's `add_mlir_interface` CMake macro and the adjacent `.td` files defining the interfaces.

## Integration Points
Generated interface headers are included by `MaskableOpInterface.h` and `MaskingOpInterface.h`, then used by Vector ops in `VectorOps.td`, especially `vector.mask` and maskable operations such as transfers and reductions.

## Risks
If an interface is not registered here, generated include files will be missing and Vector dialect builds will fail. Interface target names must match the `.td`/header include naming convention.

## Test/Build Signals
Successful generation of `MaskableOpInterface.h.inc` and `MaskingOpInterface.h.inc` is the main build signal. Operation interface tests and compilation of `VectorOps.h` exercise the generated artifacts.

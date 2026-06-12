# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/IR/CMakeLists.txt

## Purpose
Configures generation of Bufferization IR dialect, interfaces, enums, and documentation.

## Important APIs/Data Structures
Uses `add_mlir_dialect(BufferizationOps bufferization)`, `add_mlir_interface` for allocation/deallocation/view-flow/bufferizable/type interfaces, TableGen for enums, and dialect documentation generation.

## Control Flow
CMake creates TableGen targets for all Bufferization operation and interface include fragments, then exposes those targets to C++ libraries.

## Dependencies
It depends on local `.td` files for ops, base dialect, interfaces, type interfaces, and enums.

## Integration Points
The generated includes are consumed by Bufferization public headers and transform/deallocation implementations.

## Risks
Interface generation order matters because ops include several interface definitions. Missing an interface target causes generated include failures in public headers.

## Test/Build Signals
Successful generation of Bufferization op, interface, enum, and documentation artifacts validates this file.

# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Transforms/CMakeLists.txt

## Purpose
Configures generated pass declarations, C API pass registration includes, and documentation for Bufferization transforms.

## Important APIs/Data Structures
Generates `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc` with prefix `Bufferization`, registers `MLIRBufferizationPassIncGen`, and emits pass docs.

## Control Flow
CMake invokes pass TableGen over the Bufferization transform pass definitions so public pass headers and C API bindings can include generated snippets.

## Dependencies
It depends on MLIR pass TableGen infrastructure and Bufferization transform `Passes.td` in the same directory.

## Integration Points
Generated pass declarations are consumed by Bufferization transform headers and implementations.

## Risks
If pass metadata changes without regenerating these includes, factories and command-line registration drift. The C API prefix must remain stable for downstream C users.

## Test/Build Signals
Successful `MLIRBufferizationPassIncGen`, C API include generation, and `BufferizationPasses` documentation validate it.

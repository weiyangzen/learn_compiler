# Research: sources/llvm-project/mlir/lib/Bytecode/BytecodeOpInterface.cpp

## Purpose
This file instantiates the generated implementation for MLIR's `BytecodeOpInterface`, making operation-specific bytecode property serialization hooks available to the bytecode library.

## Important APIs/data structures
The source includes `mlir/Bytecode/BytecodeOpInterface.h` and then includes the generated `mlir/Bytecode/BytecodeOpInterface.cpp.inc`. The generated include supplies the interface method definitions and registration glue implied by MLIR's TableGen interface infrastructure.

## Control Flow
There is no handwritten runtime control flow beyond including the generated implementation. All behavior comes from the generated `.cpp.inc` file and the interface methods declared in the corresponding header.

## Dependencies
The file depends on the generated include being produced before compilation and on `MLIRIR`/support libraries as declared by the bytecode CMake file. It uses the `mlir` namespace.

## Integration Points
`BytecodeReader.cpp` queries `BytecodeOpInterface` when reading operation properties: registered operations with properties must implement the interface to decode native properties. The writer side is expected to use the same interface for property serialization.

## Risks
If the generated include is stale or unavailable, this library will fail to compile. Reader behavior depends on operations with native properties implementing this interface; otherwise bytecode with registered-op properties will produce errors.

## Test/build signals
Build signals are TableGen output generation, compilation of `MLIRBytecodeOpInterface`, and successful linkage into bytecode reader/writer libraries. Runtime signals should include bytecode round-trip tests for operations that implement native property bytecode hooks and negative tests for registered operations with missing interface support.

# Research: sources/llvm-project/mlir/lib/Dialect/WasmSSA/CMakeLists.txt

## Purpose
This top-level CMake file for the WasmSSA dialect adds the `IR` subdirectory. It delegates all actual dialect library definition to the IR-level CMake file.

## Important APIs/data structures
- The only build API used is `add_subdirectory(IR)`.

## Control Flow
When CMake enters the WasmSSA dialect directory, it immediately descends into `IR`, where the dialect implementation target is declared.

## Dependencies
There are no direct library dependencies in this file. Dependencies are owned by `IR/CMakeLists.txt`.

## Integration Points
This file plugs the WasmSSA dialect into the wider MLIR dialect build tree. Parent dialect CMake files include it as part of the complete dialect set.

## Risks
The file is intentionally minimal. The main risk is accidental omission of future subdirectories if WasmSSA grows transforms, conversions, or tests under this library tree.

## Test/build signals
A successful CMake configure that reaches `mlir/lib/Dialect/WasmSSA/IR` validates this file. Build failures would come from the delegated IR target rather than this file directly.

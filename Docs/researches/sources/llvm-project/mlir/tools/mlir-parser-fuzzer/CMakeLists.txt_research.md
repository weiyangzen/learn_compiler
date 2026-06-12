# Research: sources/llvm-project/mlir/tools/mlir-parser-fuzzer/CMakeLists.txt

## Purpose
This CMake file dispatches parser fuzzer builds to the bytecode and text fuzzer subdirectories.

## Important APIs/data structures
- `add_subdirectory(bytecode)` enables the bytecode parser fuzzer.
- `add_subdirectory(text)` enables the text parser fuzzer.

## Control flow
CMake processes the bytecode subdirectory first, then the text subdirectory.

## Dependencies
The subdirectories define the actual fuzzer targets and their dependencies.

## Integration points
This file integrates both parser fuzzers into the MLIR tools build when the parser fuzzer directory is included by the parent tools CMake file.

## Risks
Removing either subdirectory silently drops fuzzer coverage for that input format.

## Test/build signals
Successful configuration descends into both fuzzer subdirectories and exposes their targets.

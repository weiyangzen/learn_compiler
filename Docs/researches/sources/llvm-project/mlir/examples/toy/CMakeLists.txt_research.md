# Research: sources/llvm-project/mlir/examples/toy/CMakeLists.txt

## Purpose
Configures the MLIR Toy tutorial examples as a grouped target.

## Important APIs/Data Structures
Custom target `Toy` and macro `add_toy_chapter(name)` which adds dependencies and delegates to `add_llvm_example`.

## Control Flow
The file defines the group target/macro and adds chapter subdirectories Ch1 through Ch7.

## Dependencies
Depends on LLVM example CMake helpers and the chapter directories.

## Integration Points
Integrated from MLIR examples to build tutorial chapter executables under one `Toy` target.

## Risks
The macro assumes each chapter target name is unique and buildable via `add_llvm_example`.

## Test/Build Signals
Signals are configured chapter targets and a `Toy` aggregate target depending on them.

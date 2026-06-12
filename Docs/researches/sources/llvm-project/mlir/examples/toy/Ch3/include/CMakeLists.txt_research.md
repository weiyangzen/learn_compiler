# Research: sources/llvm-project/mlir/examples/toy/Ch3/include/CMakeLists.txt

## Purpose
Routes CMake processing from the chapter `include` directory into the `toy` subdirectory where TableGen targets for Toy headers are declared.

## Important APIs/Data Structures
- Contains a single `add_subdirectory(toy)` command.

## Control Flow
During CMake configuration, control immediately descends into `include/toy/CMakeLists.txt` for operation or interface generation rules.

## Dependencies
Depends on the `toy` subdirectory existing and containing the chapter-specific TableGen CMake file.

## Integration Points
The parent chapter `CMakeLists.txt` calls `add_subdirectory(include)`, and this file bridges that call to the actual ODS generation rules.

## Risks
If this file is omitted or the subdirectory name changes, generated Toy dialect headers will not be produced and all consumers of `toy/Dialect.h.inc` or `toy/Ops.h.inc` will fail to compile.

## Test/Build Signals
A successful configure/build should define the chapter's `ToyCh*OpsIncGen` target from the nested CMake file. Failure usually appears as missing generated include files during C++ compilation.

# Research: sources/llvm-project/orc-rt/lib/CMakeLists.txt

## Purpose
Connects the ORC-RT library build directory to its executor implementation subdirectory.

## Important APIs and Data Structures
The only build API is `add_subdirectory(executor)`, which delegates all library source selection and target creation to `lib/executor/CMakeLists.txt`.

## Control Flow
During CMake configuration, entering `orc-rt/lib` immediately descends into `executor`, where the static executor library target is defined.

## Dependencies
Depends on CMake and the existence of the `executor` subdirectory. It does not directly name source files or tests.

## Integration Points
This file integrates ORC-RT library sources into the larger LLVM build graph by making the executor library visible from the top-level ORC-RT lib directory.

## Risks
Risks are low but include broken builds if the subdirectory is renamed or if future library components are added without being included here.

## Test and Build Signals
Build signal is CMake successfully configuring and generating the `orc-rt-executor` target through the delegated subdirectory.

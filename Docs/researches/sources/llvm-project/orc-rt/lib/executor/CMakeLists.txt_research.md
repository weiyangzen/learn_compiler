# Research: sources/llvm-project/orc-rt/lib/executor/CMakeLists.txt

## Purpose
Defines the `orc-rt-executor` static library and the source files that implement executor-side ORC runtime services.

## Important APIs and Data Structures
Important build data is the `files` list containing core runtime implementations and SPSCI implementation files, followed by `add_library(orc-rt-executor STATIC ${files})`.

## Control Flow
CMake collects the listed `.cpp` files, compiles them into a static library, and makes that target available to tests and tools that need the executor runtime.

## Dependencies
Depends on CMake, the listed executor sources, platform `.inc` files included by C++ sources, and headers under `include/orc-rt` and `include/orc-rt-c`.

## Integration Points
This target is the common library consumed by ORC-RT unit tests and by tools such as `orc-executor` when that tool grows beyond its placeholder main.

## Risks
Risks include missing new implementation files, stale paths after file moves, and platform-specific source dependencies that are only discovered at compile time.

## Test and Build Signals
Build signals are successful CMake configuration and compilation of `orc-rt-executor`; unit-test link success is an additional integration signal.

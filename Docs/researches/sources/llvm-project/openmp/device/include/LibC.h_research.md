# Research: sources/llvm-project/openmp/device/include/LibC.h

## Purpose
This header declares the minimal libc-like printing interface used inside the OpenMP device runtime.

## Important APIs/Data Structures
It declares `ompx::printf(const char *Format, ...)`.

## Control Flow
There is no control flow in the header. `LibC.cpp` implements the wrapper around C ABI `vprintf`.

## Dependencies
It includes `DeviceTypes.h` for freestanding runtime types and `size_t` availability.

## Integration Points
Debug assertions, unreachable diagnostics, and selected runtime warnings call `ompx::printf`.

## Risks
On targets without real device libc support, printing may be a weak stub that returns failure, so diagnostics may not appear even when code traps.

## Test/Build Signals
Build success verifies the declaration is usable in device code. Runtime debug output depends on target-specific `vprintf` support.

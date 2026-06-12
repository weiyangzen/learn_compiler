# Research: sources/llvm-project/openmp/device/include/Workshare.h

## Purpose
This small header declares initialization for the OpenMP device worksharing subsystem.

## Important APIs/Data Structures
It declares `ompx::workshare::init(bool IsSPMD)`.

## Control Flow
There is no implementation flow in the header. `Workshare.cpp` initializes per-team dynamic scheduling tracker state.

## Dependencies
The header has no includes beyond its guard and namespace declarations.

## Integration Points
`Kernel.cpp` calls `workshare::init` during runtime initialization after synchronization, mapping, and state initialization.

## Risks
The minimal API hides substantial implementation state in `Workshare.cpp`; initialization order still matters even though the header gives little context.

## Test/Build Signals
Build validates the declaration. Runtime loop scheduling tests are the meaningful signal for correct initialization.

# Research: sources/yasm/tools/genperf/genperf.c

## Purpose
Custom gperf-like generator that reads keyword specs and writes C minimal-perfect-hash lookup functions.

## Important APIs/Data Structures
Defines keyword/list structures, `report_error`, `make_c_tab`, `perfect_gen`, `main`, and calls `findhash()`.

## Control Flow
Control flow is organized around C functions `report_error`, `yasm__fatal`, `make_c_tab`, `perfect_gen`, `main`. The file initializes local state, validates input or module state, calls libyasm or libc helpers, and returns status or generated output according to its role.

## Dependencies
Depends on the C compiler, libc, local headers shown in the include list, and any libyasm APIs referenced by the implementation.

## Integration Points
Integrates either as a build-time utility or as a Yasm module/plugin component compiled by the adjacent CMake or Automake rules.

## Risks
Main risks are fixed-size buffers, ownership of allocated data, old C portability assumptions, and API contract drift with libyasm or generated-source consumers.

## Test/Build Signals
Build success, successful execution of the relevant tool or module registration path, and downstream generated-output comparisons are the useful signals.

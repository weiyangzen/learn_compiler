# Research: sources/yasm/tools/genperf/perfect.c

## Purpose
Minimal perfect hash construction engine adapted for Yasm genperf.

## Important APIs/Data Structures
Exports `phash_log2()` and `findhash()`; internal helpers map keys through salted initial hashes, bucket tables, scramble arrays, and augmenting paths.

## Control Flow
Control flow is organized around C functions none visible in this file. The file initializes local state, validates input or module state, calls libyasm or libc helpers, and returns status or generated output according to its role.

## Dependencies
Depends on the C compiler, libc, local headers shown in the include list, and any libyasm APIs referenced by the implementation.

## Integration Points
Integrates either as a build-time utility or as a Yasm module/plugin component compiled by the adjacent CMake or Automake rules.

## Risks
Main risks are fixed-size buffers, ownership of allocated data, old C portability assumptions, and API contract drift with libyasm or generated-source consumers.

## Test/Build Signals
Build success, successful execution of the relevant tool or module registration path, and downstream generated-output comparisons are the useful signals.

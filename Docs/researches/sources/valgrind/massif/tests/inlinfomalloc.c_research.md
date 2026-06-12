# Research: sources/valgrind/massif/tests/inlinfomalloc.c

## Purpose
This fixture tests Massif call-stack attribution when allocation calls pass through inline functions and mixed inline/noinline paths.

## Important APIs and Data Structures
- Uses `malloc`.
- Defines always-inline functions `fun_a` through `fun_f` and noinline functions `fun_noninline_m`, `fun_noninline_n`, and `fun_noninline_o`.
- `alloc` is the direct malloc wrapper.

## Control Flow
- `main` seeds `result` and calls several paths that reach `alloc`.
- Inline functions accumulate static local state before forwarding to the next function.
- Some paths cross noinline boundaries before returning to inline functions.

## Dependencies
- Depends on compiler support for `inline __attribute__((always_inline))` and `__attribute__((noinline))`.
- Uses debug inline info for meaningful Massif output.

## Integration Points
- Exercises Massif's inline-frame filtering in `filter_IPs`, including `VG_(get_fnname_inl)` and `InlIPCursor`.

## Risks
- Compiler optimization and debug-info quality strongly affect inline stack visibility.
- The file suppresses warnings in `Makefile.am`, signaling that compiler diagnostics are expected.

## Test/Build Signals
- Passing output shows allocation attribution through inline frames rather than losing or duplicating inline call sites.

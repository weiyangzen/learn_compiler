# Research: sources/valgrind/memcheck/tests/varinfo1.c

## Purpose

`varinfo1.c` is a Memcheck debug-info test for variable location identification in a zero-biased executable. It creates defined addressable locations on heap, globals, arrays, and stack, then injects an undefined byte into each so Memcheck reports where it believes the problematic address lives.

## Important APIs/Data Structures

- `croak(void *aV)` is the shared error generator: it saves one byte at address `aV`, overwrites it with an undefined byte from a heap allocation, calls `VALGRIND_CHECK_MEM_IS_DEFINED(a, 1)`, restores the byte, and frees the source.
- Globals include uninitialised and initialised scalars/arrays: `global_u1`, `global_i1`, `global_u2[10]`, and `global_i2[10]`.
- `main()` allocates a three-byte heap block and declares local `int local`.

## Control Flow

`main()` allocates `onheap`, calls `croak(onheap + 1)`, frees it, then calls `croak()` on addresses inside each global and on the stack local. Each `croak()` call forces one Memcheck definedness check to fail while preserving the target byte afterward.

## Dependencies

The file uses stdio, stdlib, assert, and `memcheck/memcheck.h`. Its purpose depends on compiling with debug information and Valgrind client requests being available.

## Integration Points

This source is part of the `varinfo` family used to validate Memcheck's `--read-var-info` style diagnostics. Expected output should identify heap offsets, global variable names, array element offsets, and stack locals in a zero-biased executable.

## Risks

The test requires addressable target bytes; `croak()` assumes the caller passes a valid one-byte location. Debug-info quality depends on compiler flags and optimization level, so expected variable descriptions can vary if built without `-g` or with aggressive optimization. The stack local is uninitialised as a C value, but only its address is used as storage.

## Test/Build Signals

Build should use `-g` and include the Valgrind headers. Under Memcheck, each `VALGRIND_CHECK_MEM_IS_DEFINED` call should produce a diagnostic with useful variable-location text. A clean process exit status is expected after the intentional reports.

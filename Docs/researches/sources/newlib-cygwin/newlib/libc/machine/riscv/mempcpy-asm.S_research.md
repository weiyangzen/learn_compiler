# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/mempcpy-asm.S

## Purpose
Implements vectorized RISC-V `mempcpy` for fast vector builds.

## Important APIs/Data Structures
Exports `mempcpy`; uses vector byte load/store loops and returns the running destination pointer.

## Control Flow
Copies optional alignment prologue and bulk vector chunks, then returns `dst + n` in `a0`.

## Dependencies
Depends on `__riscv_vector`, non-size-optimized build macros, and optional `__riscv_misaligned_fast` behavior.

## Integration Points
Paired with `mempcpy.c` generic selector.

## Risks
Risks include incorrect return value after zero length or alignment prologue and vector loop count underflow.

## Test/Build Signals
Tests should compare copied bytes with `memcpy` and verify the returned pointer for zero, small, and large lengths.

# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memcpy-asm.S

## Purpose
Implements RISC-V assembly `memcpy` for size-optimized and vector configurations.

## Important APIs/Data Structures
Exports `memcpy`. The size path is a byte loop; the vector path uses `vsetvli`, `vle8.v`, `vse8.v`, and optional destination alignment prologue.

## Control Flow
For size builds it copies bytes from source to destination until count is zero. For vector builds it may align destination for larger copies, then copies vector chunks until all bytes are moved and returns the original destination in `a0`.

## Dependencies
Depends on `sys/asm.h` indirectly through register-size assumptions, `__riscv_vector`, `__riscv_misaligned_fast`, and optimization macros.

## Integration Points
Works with `memcpy.c`, which supplies the non-vector speed-oriented C implementation.

## Risks
Risks include overlap misuse inherited from `memcpy`, alignment prologue length, and preserving the return pointer while using running pointers.

## Test/Build Signals
Build size, vector, and scalar-C paths. Tests should cover zero length, short lengths, unaligned source/destination, and large copies.

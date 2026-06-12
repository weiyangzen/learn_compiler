# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/ffs.c

## Purpose
Implements RISC-V `ffs`, returning the one-based index of the least significant set bit in an `int`.

## Important APIs/Data Structures
Exports `ffs(int)`. On RV32 it delegates to `__builtin_ffs`; on other XLEN it uses a manual loop over bit positions.

## Control Flow
If the input word is zero it returns 0. Otherwise RV64-style builds increment an index until `(1 << i) & word` is nonzero and return that one-based index.

## Dependencies
Includes `strings.h` and depends on `__riscv_xlen`.

## Integration Points
Overrides/provides the libc `ffs` symbol for RISC-V targets.

## Risks
Risk is using `1 << i` with signed `int` as `i` approaches the sign bit; tests should include high-bit inputs.

## Test/Build Signals
Build signal is successful compilation for RV32 and RV64. Tests should cover zero, every bit position, and negative inputs with the sign bit set.

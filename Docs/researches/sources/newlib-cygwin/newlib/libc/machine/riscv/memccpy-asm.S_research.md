# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memccpy-asm.S

## Purpose
Implements vectorized RISC-V `memccpy` when vector support and speed-oriented builds are enabled.

## Important APIs/Data Structures
Exports `memccpy`. Uses vector byte loads/stores, `vfirst.m` to find the stop byte, `vl` to advance, and optional `lpad` for landing-pad builds.

## Control Flow
Returns NULL for zero length or no match. Otherwise it loops over vector chunks, copies each chunk, stops at the first matching byte, copies through that byte, and returns the destination pointer just past it.

## Dependencies
Depends on `__riscv_vector`, not `__OPTIMIZE_SIZE__`, not `PREFER_SIZE_OVER_SPEED`, and vector ISA instructions.

## Integration Points
Selected in cooperation with `memccpy.c` wrapper.

## Risks
Risks include fault-first load behavior, exact return pointer after match, and copying only through the matched byte.

## Test/Build Signals
Build vector-enabled RISC-V. Tests should cover no match, match at first/last byte of a vector chunk, zero length, and return value.

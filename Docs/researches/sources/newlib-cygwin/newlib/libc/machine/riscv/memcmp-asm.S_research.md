# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memcmp-asm.S

## Purpose
Implements vectorized RISC-V `memcmp` for fast builds.

## Important APIs/Data Structures
Exports `memcmp`; uses vector byte loads, `vmsne.vv`, `vfirst.m`, `vrgather.vx`, and scalar subtraction of mismatched bytes.

## Control Flow
Loops over chunks until a mismatch lane is found or length reaches zero. On mismatch it gathers the two differing bytes, masks them to unsigned bytes, subtracts, and returns the result; otherwise returns zero.

## Dependencies
Depends on vector ISA and the same feature guard as the C selector.

## Integration Points
Selected with `memcmp.c` to replace generic comparison under vector fast builds.

## Risks
Risks include signedness of byte difference, first-mismatch ordering, and zero-length equality.

## Test/Build Signals
Tests should cover equal buffers, first/middle/last mismatch, all byte values including >127, and lengths spanning multiple vector chunks.

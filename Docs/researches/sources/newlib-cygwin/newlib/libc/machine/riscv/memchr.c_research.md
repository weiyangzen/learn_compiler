# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memchr.c

## Purpose
Implements scalar RISC-V `memchr` when vector assembly is not selected.

## Important APIs/Data Structures
Exports `memchr`. Uses `MV_SZ`, `SZREG`, `uintxlen_t`, `uintlslen_t`, `__libc_splat_byte`, `__libc_detect_null`, and optional Zbb count-zero helpers.

## Control Flow
The routine aligns the source pointer, checks leading bytes, scans word-sized chunks by XORing against a repeated target byte, detects candidate bytes with null-detection logic, identifies the exact byte either by Zbb index or byte checks, then scans the tail bytewise.

## Dependencies
Includes `sys/asm.h`, `stddef.h`, and `rv_string.h`; depends on Zilsd, Zbb, size-optimization, and vector feature macros.

## Integration Points
Fallback/standard implementation paired with `memchr-asm.S` for vector builds.

## Risks
Risks include unaligned word loads, Zilsd split-word checks, endian-dependent byte index, and correct behavior when `c` has high bits set.

## Test/Build Signals
Build scalar and vector-excluded configurations. Tests should cover target at every alignment and byte position, no match, zero length, and high-bit byte values.

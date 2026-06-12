# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/rv_string.h

## Purpose
Provides inline helper primitives shared by RISC-V C string/memory routines.

## Important APIs/Data Structures
Defines `__libc_detect_null`, `__libc_strcpy`, and `__libc_splat_byte`. Uses `uintxlen_t`/`uintlslen_t`, Zbb byte-or-combine intrinsics, Zbkb pack instructions, endian-aware count-zero macros, and hardware-misalignment feature checks.

## Control Flow
Null detection uses either Zbb `orc.b` plus count-zero helpers or a classic high-bit mask expression. `__libc_strcpy` copies whole XLEN words until a null byte is detected, then finishes bytewise and returns either start or terminating address. `__libc_splat_byte` broadcasts a byte by Zbkb pack instructions or shifts/ors.

## Dependencies
Includes `stdbool.h`, `newlib.h`, and `xlenint.h`, optionally `riscv_bitmanip.h`.

## Integration Points
Consumed by `strcpy.c`, `stpcpy.c`, `strlen.c`, `memchr.c`, and `memrchr.c`.

## Risks
Risks include unaligned word loads on targets without safe misaligned access, endian-sensitive byte index computation, and feature macro assumptions for Zbb/Zbkb/Zilsd.

## Test/Build Signals
Build signals are successful compilation across RV32/RV64 with and without Zbb/Zbkb and size-optimized modes. Tests should stress every byte position in a word and misaligned addresses.

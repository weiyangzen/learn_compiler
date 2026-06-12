# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/strlen.c

## Purpose
Implements RISC-V `strlen` with bytewise size mode and word-at-a-time speed mode.

## Important APIs/Data Structures
Exports `strlen`. Uses `uintxlen_t`, `__libc_detect_null`, and optional Zbb `orc.b` count-zero helpers to locate the null byte inside the terminating word.

## Control Flow
Size mode increments until NUL. Speed mode advances to word alignment bytewise, scans XLEN words until a zero byte is detected, prevents compiler over-optimization around the loaded pointer, then computes the byte index of the terminator.

## Dependencies
Includes `sys/types.h`, `string.h`, `stdint.h`, and `rv_string.h`.

## Integration Points
Provides the RISC-V machine `strlen` selected by `Makefile.inc`.

## Risks
Risks include unaligned prelude correctness, endian-sensitive byte-index calculation, and reading past valid memory if callers violate C string requirements near inaccessible pages.

## Test/Build Signals
Tests should cover empty strings, lengths 1..wordsize*2, every alignment, RV32/RV64, and Zbb/non-Zbb builds.

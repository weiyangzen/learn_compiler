# Research: sources/newlib-cygwin/newlib/libc/machine/x86_64/memcpy.S

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/x86_64/memcpy.S` implements the x86_64 assembly `memcpy` routine for newlib's machine string library.

## Important APIs and Data Structures

- Primary public symbols or entry points: `memcpy`.
- Assembly or exported labels detected: `SYM (memcpy)`, `byte_copy`, `loop`, `quadword_aligned`, `quadword_copy`.
- Direct includes: `x86_64mach.h`.

## Control Flow

`memcpy` saves the destination in the return register, uses the ABI argument registers for destination/source/length, copies through x86_64 string or scalar instructions, and returns the original destination.

## Dependencies

The file depends on direct includes `x86_64mach.h`; SysV x86_64 register ABI and `x86_64mach.h` assembler macro definitions.

## Integration Points

This file is part of the x86_64 machine libc layer and supports assembly implementations or math internals selected by the machine build.

## Risks

Assembly routines must preserve the SysV ABI register contract and keep symbol-prefix macros compatible with the configured toolchain.

## Test and Build Signals

Source size signal: 113 lines. x86_64 builds should assemble with the configured symbol prefix and pass memcpy/memset/setjmp or long-double layout consumers.

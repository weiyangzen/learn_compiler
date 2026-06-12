# Research: sources/newlib-cygwin/newlib/libc/machine/microblaze/mb_endian.h

## Purpose

`mb_endian.h` centralizes MicroBlaze inline-assembly load/store mnemonics for code that wants byte-invariant 32-bit memory access.

## Important APIs and Data Structures

The important macros are `LOAD4BYTES(rD,rA,rB)` and `STORE4BYTES(rD,rA,rB)`. Under `__LITTLE_ENDIAN__` they expand to reverse load/store instructions `lwr` and `swr`; otherwise they expand to `lw` and `sw`.

## Control Flow

The header has no runtime flow. Preprocessor selection chooses the mnemonic strings that string routines splice into inline assembly.

## Dependencies

It depends on the compiler defining `__LITTLE_ENDIAN__` accurately for the MicroBlaze multilib and on the target assembler accepting the selected mnemonics.

## Integration Points

The header is included by MicroBlaze optimized string routines when `HAVE_HW_PCMP` is enabled. It keeps the hardware compare paths independent of target byte order.

## Risks

Wrong endian detection would make word loads/stores observe bytes in the wrong order, breaking string comparison and copy termination logic in subtle aligned cases.

## Test and Build Signals

Build signals are successful compilation of hardware-PCMP string routines for both endian multilibs. Runtime signals are identical `strcmp`, `strcpy`, and `strlen` behavior on little- and big-endian MicroBlaze targets.

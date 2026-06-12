# Research: sources/uclibc-ng/libc/sysdeps/linux/xtensa/bits/setjmp.h

## Purpose

Defines the Xtensa machine representation of `__jmp_buf`.

## Important APIs/Data Structures

The important data structure is the architecture-sized integer array used to store stack pointer, PC, registers, and window spill information for setjmp/longjmp.

## Control Flow

No runtime flow exists; `setjmp.S` writes this layout and `__longjmp.S` reads it.

## Dependencies

Depends on Xtensa ABI register state and the setjmp implementation files.

## Integration Points

Integrated with `<setjmp.h>`, `jmpbuf-offsets.h`, and non-local jump support.

## Risks

Any size/layout change must be synchronized with assembly offsets; otherwise longjmp restores corrupt state.

## Test/Build Signals

Signals are compile-time ABI checks and runtime setjmp/longjmp tests across nested calls.

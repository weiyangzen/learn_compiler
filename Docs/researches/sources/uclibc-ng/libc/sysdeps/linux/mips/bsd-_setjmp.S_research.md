# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bsd-_setjmp.S

## Purpose

This MIPS assembly file implements the BSD-flavored `bsd-_setjmp` setjmp entry point, which saves register state without the full SysV signal-mask behavior.

## Important APIs and Data Structures

Important labels are the assembly entry labels declared in this source; aliases/visibility records are no public aliases are declared directly. It uses MIPS GP setup and jumps into the shared setjmp machinery.

## Control Flow

The wrapper prepares the signal-mask-save flag required by the BSD variant, performs any PIC setup, and branches to the common MIPS setjmp save path.

## Dependencies

It depends on `sys/regdef.h`, `sys/asm.h`, `setjmp.S` conventions, and the MIPS jump-buffer layout.

## Integration Points

It integrates legacy BSD `_setjmp`/`setjmp` semantics with the common uClibc MIPS setjmp implementation.

## Risks

The risk is semantic drift between BSD no-mask behavior and normal `setjmp`; the entry must also preserve GP correctly in PIC builds.

## Test/Build Signals

Build signals are successful assembly from `SSRC-y`. Runtime signals compare `_setjmp`/`setjmp` signal-mask behavior and longjmp return values.

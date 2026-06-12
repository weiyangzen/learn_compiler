# Research: sources/newlib-cygwin/newlib/libc/machine/d10v/setjmp.S

## Purpose
Implements D10V `setjmp` and `longjmp` with a documented compact jump-buffer layout.

## Important APIs/Data Structures
Exports `setjmp` and `longjmp`. The buffer stores `R6-R11`, `R13` return address, and `R15` stack pointer in 16-bit/paired stores.

## Control Flow
`setjmp` stores callee-saved registers and returns zero via `R13`. `longjmp` restores them, places `val` in `R0`, converts zero to one using conditional execution, and jumps to `R13`.

## Dependencies
Depends on D10V assembly syntax, STABS debug directives, and ABI register conventions for arguments in `R0/R1` and return address in `R13`.

## Integration Points
Built as D10V libc nonlocal jump support through `Makefile.inc`.

## Risks
Risks include buffer offset mismatch, paired store/load ordering, and conditional zero-to-one conversion correctness.

## Test/Build Signals
Assemble for D10V and run setjmp/longjmp ABI tests, including preserved `R6-R11`, SP restore, and zero value conversion.

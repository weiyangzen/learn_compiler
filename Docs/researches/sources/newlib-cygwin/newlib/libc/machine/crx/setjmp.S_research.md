# Research: sources/newlib-cygwin/newlib/libc/machine/crx/setjmp.S

## Purpose
Implements CRX `_setjmp` and `_longjmp` using CompactRISC register save/restore instructions.

## Important APIs/Data Structures
Exports `_setjmp` and `_longjmp`. The jump buffer contains `r7-r13`, `ra`, and `sp`, saved/restored with `storm/loadm` plus explicit stack-pointer storage.

## Control Flow
`_setjmp` stores the callee-saved register set and stack pointer, then returns zero. `_longjmp` restores registers and SP, moves the requested value to the return register, substitutes one for zero, and jumps to `ra`.

## Dependencies
Depends on CRX assembly syntax, register conventions, and a `jmp_buf` matching the stored sequence.

## Integration Points
Built by CRX `Makefile.inc` as the target implementation of C nonlocal jumps.

## Risks
Risks include `storm/loadm` register ordering, fixed buffer offsets, and restoring `sp` before return-value setup if ABI expectations change.

## Test/Build Signals
Assemble for CRX and run setjmp/longjmp tests covering zero conversion, callee-saved registers, and nested buffers.

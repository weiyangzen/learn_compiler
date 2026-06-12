# Research: sources/newlib-cygwin/newlib/libc/machine/rl78/setjmp.S

## Purpose
Implements RL78 `_setjmp` and `_longjmp` with explicit jump-buffer layout for registers, stack, segment registers, and return PC.

## Important APIs/Data Structures
Exports `_setjmp` and `_longjmp`. Defines register-address constants that differ for `__RL78_G10__`, plus macros `_save`, `_saveb`, `_load`, `_loadb`, and `_push`. The documented buffer stores R0-R23, SP, ES, CS, and PC.

## Control Flow
`_setjmp` locates the buffer from the caller stack, saves register pairs, computes the post-return SP, stores ES/CS and PC halves, clears the return register, and returns. `_longjmp` normalizes a zero value to one, restores SP, pushes saved PC and registers onto the new stack frame, restores registers and segment state, then returns through the saved PC.

## Dependencies
Depends on RL78 assembler syntax, stack layout, segment registers, and the ABI's return register conventions.

## Integration Points
Provides libc nonlocal-jump support for RL78 and is selected by RL78 `Makefile.inc`.

## Risks
Risks include stack-offset drift, G10 versus non-G10 register address differences, segmented PC reconstruction, and interrupt safety while the stack is being restored.

## Test/Build Signals
Build signal is successful assembly for both G10 and non-G10 configurations. Runtime tests should verify register preservation, segment restoration, stack restoration, and zero/nonzero longjmp results.

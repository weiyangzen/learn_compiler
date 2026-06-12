# Research: sources/newlib-cygwin/newlib/libc/machine/bfin/longjmp.S

## Purpose
Restores a Blackfin `jmp_buf` and resumes execution from the matching `_setjmp`, implementing `_longjmp`.

## Important APIs/Data Structures
Exports `_longjmp`. It interprets fixed offsets in the jump buffer for P registers, FP/SP, data registers, ASTAT, loop counters, accumulators, index/modifier/length/base registers, and saved `RETS`.

## Control Flow
The function loads the buffer pointer, temporarily preserves original P0 and the requested return value on the stack, restores the full saved register state, installs the saved return address in `RETS`, forces a zero requested value to one, and returns with `RTS`.

## Dependencies
Depends on the exact buffer layout produced by Blackfin `setjmp.S`, Blackfin register names/instructions, and the C ABI convention for `_longjmp(env, val)`.

## Integration Points
Pairs with `_setjmp` in the same directory and is added by the Blackfin `Makefile.inc`. It provides libc nonlocal control transfer for Blackfin.

## Risks
Any offset mismatch corrupts restored state. Stack switching while preserving P0/value is delicate, and restoring status/loop registers can interact with interrupted hardware loops.

## Test/Build Signals
Build by assembling for Blackfin. Runtime signals are setjmp/longjmp tests for zero and nonzero values, preserved callee state, stack restoration, and nested jumps.

# Research: sources/uclibc-ng/libc/sysdeps/linux/microblaze/setjmp.S

## Purpose

This assembly file saves the MicroBlaze execution environment for `_setjmp`, `setjmp`, `and __sigsetjmp`.

## Important APIs and Data Structures

Important symbols are `_setjmp`, `setjmp`, `hidden __sigsetjmp`, `and the tail call to __sigjmp_save. The buffer stores r1`, `r15`, `r2`, `r13`, `r18 through r31 in the layout later consumed by __longjmp.S`.

## Control Flow

`_setjmp` sets the save-signal-mask flag to zero; `setjmp` sets it to one; both fall into `__sigsetjmp`, which writes register state to the buffer pointed to by `r5` and branches to `__sigjmp_save` for signal-mask handling.

## Dependencies

It depends on `sysdep.h`, `__sigjmp_save`, and the MicroBlaze ABI's callee-preserved register set.

## Integration Points

The public setjmp family, longjmp implementation, and pthread cancellation/unwind helpers all depend on this buffer layout and signal-mask flag convention.

## Risks

The risk is layout drift: every stored offset must match `bits/setjmp.h`, `__longjmp.S`, and unwind predicates. Skipping a preserved register can corrupt callers after longjmp.

## Test/Build Signals

Build signals are assembly and hidden symbol resolution; runtime signals include setjmp returning zero initially, longjmp returning the requested value, and signal-mask behavior differences between `_setjmp` and `setjmp`.

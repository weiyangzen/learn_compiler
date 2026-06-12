# Research: sources/newlib-cygwin/newlib/libc/machine/rx/setjmp.S

## Purpose
Implements RX `_setjmp` and `_longjmp`.

## Important APIs/data structures
Exports `_setjmp` and `_longjmp`. The documented jump buffer stores R0-R15 and PC at fixed 4-byte offsets.

## Control flow
`_setjmp` saves all general registers and the return PC from the stack, then returns zero. `_longjmp` normalizes zero return to one, patches the saved stack return address with the saved PC, restores registers, places the return value in restored `r1`, and returns.

## Dependencies
Depends on RX ABI, stack layout, and jmp_buf offsets.

## Integration points
Supplies RX nonlocal jump support via `Makefile.inc`.

## Risks
Interrupt safety is explicitly considered, but stack/PC rewriting remains fragile. Header jmp_buf layout must match these offsets.

## Test/build signals
Tests should verify return values, nested setjmp/longjmp, preserved callee registers, and stack sanity after jumps.

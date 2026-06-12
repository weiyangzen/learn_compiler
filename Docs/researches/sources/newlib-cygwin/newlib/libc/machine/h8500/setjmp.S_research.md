# Research: sources/newlib-cygwin/newlib/libc/machine/h8500/setjmp.S

## Purpose
Implements H8/500 `_setjmp` and `_longjmp`.

## Important APIs/Data Structures
Exports `_setjmp` and `_longjmp`. The buffer stores `r7`, `r6`, `r5`, and the return address fetched from the stack.

## Control Flow
`_setjmp` saves registers and stack return address, clears `r0`, and returns. `_longjmp` restores registers, writes the saved return address back to the stack, moves `val` to `r0`, converts zero to one, and returns.

## Dependencies
Depends on H8/500 assembly syntax and ABI use of stack-stored return addresses.

## Integration Points
Built by H8/500 `Makefile.inc` as target nonlocal jump support.

## Risks
Risks include minimal saved state missing ABI-required registers, return-address stack manipulation, and zero-to-one conversion.

## Test/Build Signals
Run setjmp/longjmp tests validating return values, stack restoration, and preserved registers.

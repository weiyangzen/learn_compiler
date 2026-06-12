# Research: sources/newlib-cygwin/newlib/libc/machine/fr30/setjmp.S

## Purpose
Implements FR30 `setjmp`/`longjmp` with macros for sequential buffer saves/restores.

## Important APIs/Data Structures
Exports `setjmp` and `longjmp`. The buffer layout stores `R8-R15` and `RP`, with comments documenting offsets.

## Control Flow
`setjmp` saves the registers, stores `RP`, returns zero in `r4`, and `ret`s. `longjmp` restores registers and `RP`, moves the requested value to the return register, converts zero to one, and returns.

## Dependencies
Depends on FR30 assembly syntax, `RP` return pointer semantics, and ABI argument/return registers (`r4` buffer/result, `r5` value).

## Integration Points
Built as the FR30 libc nonlocal jump implementation.

## Risks
Risks include the sequential pointer update changing the input buffer register and exact `RP` placement. Zero-to-one conversion must use the ABI return register.

## Test/Build Signals
Assemble for FR30 and run setjmp/longjmp tests for preserved registers and return values.

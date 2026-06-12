# Research: sources/newlib-cygwin/winsup/cygwin/x86_64/memcpy.S

## Purpose
Thin wrapper that instantiates `bcopy.S` as x86_64 `memcpy`.

## Important APIs/data structures
Defines `MEMCOPY` and includes `bcopy.S`, producing the `memcpy` symbol with no-overlap copy semantics and destination return value.

## Control flow
No local runtime flow beyond preprocessing; actual copy logic comes from `bcopy.S`.

## Dependencies
Depends entirely on `bcopy.S` and assembly macros.

## Integration points
Integrates the common copy template into libc's `memcpy` symbol.

## Risks
Overlap is undefined by this instantiation; callers requiring overlap safety must use `memmove`.

## Test/build signals
Build signal is successful assembly of the included template; runtime signal is libc memory-copy tests.

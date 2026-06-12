# Research: sources/newlib-cygwin/winsup/cygwin/x86_64/mempcpy.S

## Purpose
Thin wrapper that instantiates `bcopy.S` as GNU-style `mempcpy`.

## Important APIs/data structures
Defines `MEMCOPY` and `POST`, producing `mempcpy` with no-overlap copy semantics and return value set to destination plus byte count.

## Control flow
No local runtime flow beyond preprocessing; `POST` changes return-value setup in `bcopy.S`.

## Dependencies
Depends on `bcopy.S` and assembly macros.

## Integration points
Provides libc's `mempcpy` extension symbol.

## Risks
Return pointer arithmetic must remain byte-based; overlap remains undefined due to `MEMCOPY`.

## Test/build signals
Build/link signal is availability of `mempcpy`; tests should verify copied bytes and return pointer.

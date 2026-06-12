# Research: sources/newlib-cygwin/winsup/cygwin/x86_64/wmemcpy.S

## Purpose
Thin wrapper that instantiates `bcopy.S` as wide-character `wmemcpy`.

## Important APIs/data structures
Defines `MEMCOPY` and `WIDE`, causing the template to export `wmemcpy`, scale count by `sizeof(wchar_t)`, and return the destination.

## Control flow
No local runtime flow beyond preprocessing; generated copying is the common `bcopy.S` template.

## Dependencies
Depends on `bcopy.S`, assembly macros, and Cygwin's wide-character element size assumption.

## Integration points
Provides libc `wmemcpy` for wide-character memory operations.

## Risks
Wide count scaling must match `wchar_t`; overlap remains undefined like `memcpy`.

## Test/build signals
Build signal is assembly of the included template; runtime tests should verify element-count scaling.

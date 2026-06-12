# Research: sources/newlib-cygwin/winsup/cygwin/x86_64/wmempcpy.S

## Purpose
Thin wrapper that instantiates `bcopy.S` as wide-character `wmempcpy`.

## Important APIs/data structures
Defines `MEMCOPY`, `WIDE`, and `POST`, causing the template to export `wmempcpy`, scale count for wide elements, and return the post-copy pointer.

## Control flow
No local runtime flow beyond preprocessing; `bcopy.S` supplies copying and `POST` return behavior.

## Dependencies
Depends on `bcopy.S`, assembly macros, and Cygwin's `wchar_t` size.

## Integration points
Provides the wide-character post-copy libc extension.

## Risks
Return pointer and copy length must be element-scaled consistently; overlap is undefined.

## Test/build signals
Build signal is assembly/link success; runtime tests should verify copy content and returned pointer.

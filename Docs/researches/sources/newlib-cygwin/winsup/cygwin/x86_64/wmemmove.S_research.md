# Research: sources/newlib-cygwin/winsup/cygwin/x86_64/wmemmove.S

## Purpose
Thin wrapper that instantiates `bcopy.S` as wide-character `wmemmove`.

## Important APIs/data structures
Defines `MEMMOVE` and `WIDE`, causing the template to export `wmemmove`, scale count by `sizeof(wchar_t)`, and preserve overlap semantics.

## Control flow
No local runtime flow beyond preprocessing; overlap-aware copying comes from `bcopy.S`.

## Dependencies
Depends on `bcopy.S`, assembly macros, and the wide-character element size.

## Integration points
Provides libc `wmemmove` for overlapping wide-character memory ranges.

## Risks
Both overlap handling and wide count scaling must be correct.

## Test/build signals
Build signal is template assembly; runtime tests should cover overlapping wide ranges.

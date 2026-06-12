# Research: sources/newlib-cygwin/winsup/cygwin/x86_64/bcopy.S

## Purpose
Shared x86_64 assembly template for `bcopy`, `memcpy`, `memmove`, `mempcpy`, and wide-character variants selected by preprocessor defines.

## Important APIs/data structures
Exports different symbols through `ENTRY3` depending on `MEMCOPY`, `MEMMOVE`, `WIDE`, and `POST`; implements forward and backward byte/quadword copying.

## Control flow
The template normalizes argument order, scales count for `WIDE`, prepares return value, detects overlap unless disabled, copies aligned ranges with `rep movsq`, handles misalignment by writing boundary words, copies backward with `std`/`cld` for overlap, and falls back to `rep movsb` for short counts.

## Dependencies
Depends on `<machine/asm.h>`, x86_64 calling conventions, and wrapper files that define mode macros before including it.

## Integration points
Provides core libc memory-copy routines used by most C/C++ code in Cygwin.

## Risks
Overlap decisions, direction flag cleanup, return values, and misalignment handling have very high blast radius; `MEMCOPY` intentionally assumes no overlap.

## Test/build signals
Build signal is assembly through wrapper files; runtime signal is libc memory tests and broad application execution.

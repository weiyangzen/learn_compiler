# Research: sources/newlib-cygwin/newlib/libc/include/libgen.h

## Purpose
This header declares XPG/POSIX pathname manipulation functions `basename` and `dirname`.

## Important APIs/data structures
It undefines any existing `basename` macro, maps `basename` to `__xpg_basename`, and declares `char *basename(char *)` with assembler name `basename`. It also declares `char *dirname(char *)`.

## Control flow
There is no runtime flow. The preprocessor and asm-name annotation select the POSIX basename variant even when GNU basename variants may be available through other headers.

## Dependencies
It includes `_ansi.h`, `sys/cdefs.h`, and `sys/reent.h`, and uses C++ linkage guards.

## Integration points
Applications include this header for POSIX path component splitting. It coordinates with `string.h` behavior around GNU `basename`.

## Risks
The functions may modify their input buffer, as POSIX permits. The macro/asm-name arrangement is subtle and must preserve ABI compatibility.

## Test/build signals
Tests should cover paths with trailing slashes, root paths, empty strings, null handling as implemented, and interactions with `string.h` GNU basename declarations.

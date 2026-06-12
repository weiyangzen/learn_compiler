# Research: sources/newlib-cygwin/newlib/libc/stdio/scanf.c

## Purpose
Provides public and reentrant formatted input from stdin for normal and integer-only scanf variants.

## Important APIs/Data Structures
`scanf`, `_scanf_r`, `iscanf`, and `_iscanf_r`; delegates to `_vfscanf_r` or `_vfiscanf_r`.

## Control Flow
Each wrapper initializes stdin for small reent builds, starts a `va_list`, invokes the corresponding vfscanf engine on `_stdin_r(ptr)`, ends the argument list, and returns the assignment count or EOF.

## Dependencies
Depends on stdarg, stdin access, `local.h`, and the vfscanf engines.

## Integration Points
Connects variadic scanf APIs to the shared scanner implementation. Integer-only aliases reduce footprint.

## Risks
va_list handling and stdin initialization are the primary wrapper risks; alias settings must not create duplicate symbols.

## Test/Build Signals
Runtime signals include stdin scanning, return counts, EOF behavior, integer-only scanning, and assignment suppression.

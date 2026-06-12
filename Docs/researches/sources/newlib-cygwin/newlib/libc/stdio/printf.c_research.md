# Research: sources/newlib-cygwin/newlib/libc/stdio/printf.c

## Purpose
Provides public and reentrant formatted output to stdout for normal and integer-only printf variants.

## Important APIs/Data Structures
`_printf_r`, `printf`, `_iprintf_r`, and `iprintf`; delegates to `_vfprintf_r` or `_vfiprintf_r`.

## Control Flow
Each wrapper initializes stdout for small reent builds, starts a `va_list`, calls the corresponding vfprintf engine on `_stdout_r(ptr)`, then ends the argument list and returns the formatter result.

## Dependencies
Depends on `local.h`, stdarg, stdout access, and the vfprintf engines.

## Integration Points
Connects variadic public printf APIs to the shared formatter implementation. Integer-only aliases reduce footprint when full formatting is not required.

## Risks
Incorrect va_list lifetime or stdout initialization breaks all printf-family callers. Alias configuration must avoid duplicate or missing symbols.

## Test/Build Signals
Build signals include alias and non-alias configurations. Runtime signals include stdout formatting, integer-only formatting, return counts, and write-error propagation.

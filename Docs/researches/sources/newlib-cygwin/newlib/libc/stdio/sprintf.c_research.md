# Research: sources/newlib-cygwin/newlib/libc/stdio/sprintf.c

## Purpose
Implements unbounded string printf wrappers for full and integer-only formatting.

## Important APIs/Data Structures
`_sprintf_r`, `sprintf`, `_siprintf_r`, and `siprintf`; delegates to `_svfprintf_r` or `_svfiprintf_r` through a string-backed `FILE`.

## Control Flow
The wrapper initializes a string stream over the caller buffer, starts `va_list`, runs the selected formatter, appends a terminating NUL, ends the argument list, and returns the count.

## Dependencies
Depends on stdarg, `local.h`, private string stream fields, and vfprintf engines.

## Integration Points
Classic string formatting API and base for compatibility integer-only variants.

## Risks
Unbounded output can overflow caller buffers; this file intentionally provides that legacy behavior. NUL termination and return count still must be correct after formatter errors.

## Test/Build Signals
Runtime signals include normal formatting, integer-only formatting, NUL termination, formatter errors, and alias builds.

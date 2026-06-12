# Research: sources/newlib-cygwin/newlib/libc/stdio/snprintf.c

## Purpose
Implements bounded string printf wrappers for full and integer-only formatting.

## Important APIs/Data Structures
`_snprintf_r`, `snprintf`, `_sniprintf_r`, and `sniprintf`; delegates to `_svfprintf_r` or `_svfiprintf_r`.

## Control Flow
The wrappers validate size against `INT_MAX`, set up a fixed-size string `FILE`, run the selected formatter with a `va_list`, NUL-terminate when permitted, and return the number of characters that would have been written or an error.

## Dependencies
Depends on stdarg, errno, `limits.h`, private string stream state, and vfprintf engines.

## Integration Points
Primary bounded formatting API used by applications and by internal code needing safe string construction.

## Risks
Truncation and NUL termination semantics are externally visible. Size zero must not write through a null or zero-length buffer. Alias configuration must keep full and integer-only variants distinct.

## Test/Build Signals
Tests should cover size zero, exact fit, truncation, large size `EOVERFLOW`, return counts, and integer-only aliases.

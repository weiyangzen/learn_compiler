# Research: sources/newlib-cygwin/newlib/libc/stdio/siprintf.c

## Purpose
Implements integer-only string printf wrappers, mostly as compatibility aliases to existing integer-only formatted output APIs.

## Important APIs/Data Structures
`_siprintf_r` and `siprintf`; references `_svfiprintf_r` and related `iprintf`/`sniprintf`/`asiprintf` families.

## Control Flow
The wrapper starts a `va_list`, formats into the target string through the integer-only formatter path, ends the argument list, and returns the formatted character count.

## Dependencies
Depends on stdarg, `local.h`, and integer-only vfprintf support.

## Integration Points
Provides the `siprintf` naming variant for code that wants sprintf-like output without floating printf code size.

## Risks
Unbounded output has the same overflow risk as `sprintf`; integer-only semantics omit floating conversions.

## Test/Build Signals
Runtime signals include integer formatting to strings, return counts, and alias availability.

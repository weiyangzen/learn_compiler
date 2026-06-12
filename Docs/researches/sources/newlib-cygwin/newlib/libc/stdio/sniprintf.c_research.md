# Research: sources/newlib-cygwin/newlib/libc/stdio/sniprintf.c

## Purpose
Implements bounded integer-only string printf wrappers.

## Important APIs/Data Structures
`_sniprintf_r` and `sniprintf`; delegates to `_svfiprintf_r` using a fixed-size string stream.

## Control Flow
The wrapper validates size against `INT_MAX`, configures a string-backed `FILE` over the destination buffer, runs the integer-only formatter, NUL-terminates when possible, and returns the formatter count or error.

## Dependencies
Depends on stdarg, errno, `limits.h`, `local.h`, and integer-only vfprintf support.

## Integration Points
Bounded memory-output companion to `siprintf` and `snprintf` for integer-only builds.

## Risks
Size-zero and oversized-size handling must match snprintf conventions. Return count can exceed bytes stored, and NUL termination rules are edge-sensitive.

## Test/Build Signals
Runtime signals include truncation, size zero, exact fit, oversized size error, and integer formatting.

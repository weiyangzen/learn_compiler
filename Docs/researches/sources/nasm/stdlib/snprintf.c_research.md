# Research: sources/nasm/stdlib/snprintf.c

## Purpose
`snprintf.c` provides a fallback `snprintf()` implementation for platforms that lack both `snprintf` and `_snprintf`.

## Important APIs/Data Structures
The file conditionally defines `int snprintf(char *str, size_t size, const char *format, ...)`. It uses `va_list`, `va_start`, `va_end`, and delegates all formatting to `vsnprintf()`.

## Control Flow
When the feature-test macros indicate no native function, the wrapper starts a variadic argument list, calls `vsnprintf(str, size, format, ap)`, closes the argument list, and returns the result.

## Dependencies
It includes `compiler.h` and `nasmlib.h`, and depends on an available `vsnprintf()` implementation, either system-provided or NASM's fallback in `vsnprintf.c`.

## Integration Points
This file is part of NASM's portability library and lets code call `snprintf()` uniformly even on older C libraries.

## Risks
Correct behavior is only as strong as the selected `vsnprintf()`. Macro detection must avoid redefining a system function. Variadic forwarding is simple but must preserve the standard return value semantics from `vsnprintf()`.

## Test/Build Signals
Signals include successful builds on systems with and without native `snprintf`, formatted output matching expected truncation behavior, and no duplicate-symbol link errors when native functions exist.

# Research: sources/nasm/stdlib/strnlen.c

## Purpose
`strnlen.c` provides a fallback `strnlen()` implementation for platforms without a native function.

## Important APIs/Data Structures
The conditional API is `size_t strnlen(const char *s, size_t maxlen)`. It uses `memchr()` to locate a NUL byte inside the bounded range.

## Control Flow
The function searches the first `maxlen` bytes for `0`. If found, it returns the byte distance from `s`; otherwise it returns `maxlen`.

## Dependencies
It includes `compiler.h`, which must provide declarations or includes for `size_t` and `memchr()`. It is compiled only when `HAVE_STRNLEN` is not defined.

## Integration Points
NASM portability code can call `strnlen()` without per-platform branches when sizing bounded strings or fixed fields.

## Risks
The pointer must be valid for up to `maxlen` bytes. Macro detection must avoid redefining the system function. Behavior is intentionally bounded and does not prove the string is NUL-terminated when `maxlen` is returned.

## Test/Build Signals
Signals include return values for early NUL, NUL at the bound, no NUL in range, zero-length range, and clean builds on systems with and without native `strnlen`.

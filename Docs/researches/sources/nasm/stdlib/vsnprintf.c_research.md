# Research: sources/nasm/stdlib/vsnprintf.c

## Purpose
`vsnprintf.c` supplies a fallback `vsnprintf()` for systems without native `vsnprintf` or `_vsnprintf`.

## Important APIs/Data Structures
The file conditionally defines `int vsnprintf(char *str, size_t size, const char *format, va_list ap)`. It uses a static `snprintf_buffer[65536]` and the C library `vsprintf()`.

## Control Flow
The fallback rejects requested sizes larger than the static buffer with `nasm_panic()`, formats into the static buffer using `vsprintf()`, checks for buffer overflow, copies up to `size - 1` bytes into the caller buffer, NUL-terminates when `size > 0`, and returns the untruncated formatted length.

## Dependencies
It includes `compiler.h`, `nasmlib.h`, and `error.h`, and depends on `vsprintf()`, `memcpy()`, and NASM panic diagnostics.

## Integration Points
`snprintf.c` delegates to this function when the platform lacks both formatting APIs. Other NASM code can rely on `vsnprintf()` existing after portability-library selection.

## Risks
This is a compatibility fallback, not a fully safe implementation: `vsprintf()` writes before bounds checking, the static buffer is not thread-safe, and outputs above 65536 bytes panic. Macro detection must avoid replacing a conforming native implementation.

## Test/Build Signals
Signals include successful fallback builds on old libc targets, correct truncation/NUL termination for small buffers, correct return length, panic coverage for oversized requests, and no duplicate symbol when native `vsnprintf` exists.

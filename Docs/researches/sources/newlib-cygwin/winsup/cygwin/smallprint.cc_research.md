# Research: sources/newlib-cygwin/winsup/cygwin/smallprint.cc

## Purpose
This file provides compact printf-style formatting used inside low-level Cygwin runtime paths where full stdio formatting may be unavailable, too heavy, or unsafe. It supports narrow and wide output plus direct debug/error printing to Windows handles.

## Important APIs/data structures
- Narrow formatting: `__small_vsprintf`, `__small_sprintf`, and `small_printf`.
- Debug-only console output: `console_printf`.
- Wide formatting: `__small_vswprintf` and `__small_swprintf`.
- Helpers: `__rn` and `__wrn` render signed/unsigned integers in decimal, octal, and hex; `tmpbuf` lazily allocates temporary conversion storage from the Windows process heap.
- Supported custom specifiers include Cygwin-specific `%E` for `GetLastError`, `%R` for return values with errno suffix, `%P` for program name, `%S` for `UNICODE_STRING`, `%W` for wide strings, `%y/%Y` for prefixed hex, and lowercase-hex modifier `_`.

## Control flow
The formatter scans the format string manually, parses a small subset of flags (`+`, `0`, width, `l`, `_`, precision for strings), fetches varargs according to the specifier, and writes directly to the caller-provided buffer. It preserves the incoming Windows last-error value across formatting. If a `%R` return value is negative, it appends the current Cygwin errno.

`small_printf` formats into a fixed local buffer and writes it directly to `STD_ERROR_HANDLE`, then flushes that handle. The wide formatter mirrors the narrow implementation but writes `WCHAR` output and performs string conversions in the opposite direction where needed.

## Dependencies
The file depends on Cygwin conversion helpers (`sys_wcstombs`, `sys_mbstowcs`), global program name state, NT Unicode helpers, Windows heap and handle APIs, errno accessors, and debug/build flags.

## Integration points
`smallprint` is used by tracing, fatal/error paths, signal strings, and other runtime code that needs deterministic formatting without the full libc `printf`. `strace.cc` builds its trace lines on top of `__small_vsprintf`. `strsig.cc` uses `__small_sprintf` for signal message buffers.

## Risks
The formatters do not receive destination buffer sizes, so callers must provide sufficiently large buffers. Vararg type expectations are strict and nonstandard; mismatched format strings can corrupt output. The implementation intentionally supports only a subset of printf behavior, so adding specifiers requires careful compatibility with existing trace strings. Preserving `GetLastError` is important because tracing must not perturb caller error handling.

## Test/build signals
Tests should cover each custom specifier, signed/unsigned widths, zero padding, lowercase hex, null strings, Unicode conversion, `%R` errno suffix behavior, and `GetLastError` preservation. Build signals include successful linkage from `strace`, `strsig`, and other low-level files without relying on full stdio formatting.

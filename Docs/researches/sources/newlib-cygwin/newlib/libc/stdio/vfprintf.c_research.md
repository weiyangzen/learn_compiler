# Research: sources/newlib-cygwin/newlib/libc/stdio/vfprintf.c

## Purpose

`vfprintf.c` is the shared narrow formatted-output engine for `vfprintf`, string-output variants, allocated-output variants, and integer-only macro builds. It parses printf format strings, pulls values from `va_list`, converts them to text, and emits through either a real `FILE` or a synthetic string stream.

## Important APIs and Data Structures

- `_vfprintf_r()` and `vfprintf()` are emitted in full stream builds; `_svfprintf_r()` is selected for string-only builds.
- `INTEGER_ONLY` remaps symbols to `vfiprintf`/`_vfiprintf_r`/`_svfiprintf_r`.
- `__sbprintf()` provides an unbuffered-stream optimization when enabled.
- `union arg_val`, `get_arg()`, and `arg_type[]` support positional arguments when `_WANT_IO_POS_ARGS` is configured.
- Conversion flags include `ALT`, `HEXPREFIX`, `LADJUST`, `LONGDBL`, `LONGINT`, `QUADINT`, `SHORTINT`, `ZEROPAD`, `FPT`, `CHARINT`, and `GROUPING`.
- Output batching uses `__suio`/`__siov` or direct string/file put helpers through `PRINT`, `PAD`, `PRINTANDPAD`, and `FLUSH`.

## Control Flow

The reentrant entry initializes and locks real streams, enforces byte orientation, rejects unwritable streams, and may route unbuffered descriptors through `__sbprintf()`. String-only allocated calls allocate an initial buffer when `__SMBF` is set. The main loop copies literal text until `%`, parses flags, width, precision, length modifiers, and conversion type, obtains arguments, converts values into local or allocated buffers, emits prefixes/padding/content, updates the return count, and flushes buffered vectors. Floating conversions use `_dtoa_r()` or `_ldtoa_r()` via `cvt()`, with `vfieeefp.h` macros for sign and exponent handling; `exponent()` formats exponent suffixes.

## Dependencies

The file depends on newlib configuration, reentrancy, stdio internals, string/limits/stdint/wchar/stdarg support, locks, `local.h`, `../stdlib/local.h`, `fvwrite.h`, and `vfieeefp.h`. Floating builds depend on locale and math helpers.

## Integration Points

Many listed wrappers construct `FILE` objects and call `_svfprintf_r()` or `_svfiprintf_r()`: `vasprintf`, `vasnprintf`, `vsprintf`, `vsnprintf`, `vprintf`, descriptor printers, and integer-only `i` variants. `vfiprintf.c` includes this file with `INTEGER_ONLY`.

## Risks

The implementation is highly macro-sensitive: stream, string, integer-only, positional, C99, long-long, and long-double modes all share one body. Return-count overflow, allocation cleanup, multibyte format parsing, locale grouping, and NUL termination are common regression points. Synthetic `FILE` callers depend on exact `_flags`, `_bf`, `_p`, and `_w` semantics.

## Test and Build Signals

Build signals include full, string-only, integer-only, nano, long-long, long-double, positional, and C99-format configurations. Runtime signals include correct width/precision/padding, signed and unsigned integer bases, `%s`/`%c`/wide character handling, `%n`, floating formats including NaN/Inf/negative zero, allocation growth, stream errors, and return values matching bytes that would be written.

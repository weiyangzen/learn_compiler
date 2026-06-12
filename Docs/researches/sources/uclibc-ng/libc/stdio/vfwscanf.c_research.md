# Research: sources/uclibc-ng/libc/stdio/vfwscanf.c

## Purpose

`sources/uclibc-ng/libc/stdio/vfwscanf.c` selects one scanf-family entry point from the shared `_scanf.c` implementation.

## Important APIs/Data Structures

Visible functions are `none; compile-time selectors are L_vfwscanf; aliases/visibility entries are none. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. The selected API is controlled by the L_* macro in this file; data structures include FILE`, `input strings`, `va_list`, conversion descriptors, destination pointers, and optional wide-character scanning state.

## Control Flow

At compile time `_scanf.c` emits only the requested wrapper. At runtime the wrapper collects variadic arguments when needed and delegates to the shared formatted-input engine, which reads from a stream or string source, parses directives, stores converted values, and returns the assignment count or EOF.

## Dependencies

Depends on `_scanf.c`, `stdio input primitives`, `ctype/locale behavior inside the shared scanner`, `stdarg` for variadic forms, and wchar support for wide variants.

## Integration Points

Integrates with public `scanf`, `fscanf`, `sscanf`, `vscanf`, `vfscanf`, `vsscanf`, and wide equivalents while preserving a single scanner implementation.

## Risks

Formatted input is sensitive to field width, suppressed assignments, integer overflow, EOF versus matching failure, locale-specific whitespace/classes, and wide-character conversion errors.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.

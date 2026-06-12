# Research: sources/newlib-cygwin/newlib/libc/stdio/vasiprintf.c

## Purpose

`vasiprintf.c` implements the integer-only allocated-string `va_list` printer. It is the `iprintf` family counterpart to `vasprintf.c`, returning the formatted length and storing a malloc-backed string through `strp`.

## Important APIs and Data Structures

- `_vasiprintf_r(struct _reent *, char **, const char *, va_list)` is the core API.
- `vasiprintf(char **, const char *, va_list)` delegates through `_REENT` when enabled.
- A local synthetic `FILE f` is configured with `__SWR | __SSTR | __SMBF`.

## Control Flow

The implementation initializes a string stream with no buffer (`_bf._base` and `_p` are `NULL`) and zero writable space. The `__SMBF` flag tells the string-output backend to allocate storage. It calls `_svfiprintf_r()` to perform integer-only formatting. If formatting succeeds, it appends a NUL terminator at `f._p` and assigns the allocated base pointer to `*strp`.

## Dependencies

The file depends on stdio definitions, `limits.h`, `stdarg.h`, and `local.h`. Its main runtime dependency is `_svfiprintf_r()`, the string-only integer formatting engine emitted from `vfprintf.c` under macro selection.

## Integration Points

This is used by `asiprintf`-style callers that need allocated output without floating-point formatting support. It shares the same synthetic `FILE` contract as `vasprintf.c`, but targets `_svfiprintf_r()` instead of `_svfprintf_r()`.

## Risks

The function assumes that successful `_svfiprintf_r()` leaves `f._p` valid and leaves room for the terminator. On failure, `*strp` is not assigned here, so callers must honor the negative return. Allocation ownership transfers to the caller only on success.

## Test and Build Signals

Build signals include non-`_REENT_ONLY` public wrapper emission and linkage to `_svfiprintf_r()`. Runtime signals include allocated output for integer formats, proper NUL termination, negative return on allocation or formatting failure, and no floating-point conversion dependency.

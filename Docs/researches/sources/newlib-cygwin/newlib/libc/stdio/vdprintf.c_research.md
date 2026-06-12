# Research: sources/newlib-cygwin/newlib/libc/stdio/vdprintf.c

## Purpose

`vdprintf.c` implements full-format descriptor-based `va_list` output. It formats into temporary memory with `vasnprintf` semantics, writes to a file descriptor, and frees any heap allocation.

## Important APIs and Data Structures

- `_vdprintf_r(struct _reent *, int, const char *, va_list)` is the implementation.
- `vdprintf(int, const char *, va_list)` is the public wrapper.
- `_vdiprintf_r` and `vdiprintf` alias here under `_NANO_FORMATTED_IO`.
- `char buf[512]` provides the initial output buffer.

## Control Flow

After `_REENT_SMALL_CHECK_INIT()`, the function calls `_vasnprintf_r()` with the stack buffer and capacity. A `NULL` result returns `-1`. On success, `n` is the formatted byte length; `_write_r()` writes those bytes to `fd`. Heap storage is freed if the returned pointer differs from `buf`, then the write count or error is returned.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `stdlib.h`, `unistd.h`, `stdarg.h`, and `local.h`. It depends on `_vasnprintf_r`, `_write_r`, `_free_r`, and alias attributes.

## Integration Points

This file bridges stdio formatting and POSIX-like descriptor output. It is the full-format counterpart to `vdiprintf.c` and shares formatting behavior with `vasnprintf.c`.

## Risks

Like `dprintf`, this implementation does not loop on partial writes. The return value can be less than the formatted length if the underlying write is short. Nano aliasing routes integer-only descriptor output through this full-format implementation.

## Test and Build Signals

Runtime signals include correct writes for stack-sized and heap-sized output, proper freeing on heap growth, error propagation from formatting and writing, and format coverage matching `_svfprintf_r()`. Build signals include `_NANO_FORMATTED_IO` alias emission and `_REENT_ONLY` public wrapper control.

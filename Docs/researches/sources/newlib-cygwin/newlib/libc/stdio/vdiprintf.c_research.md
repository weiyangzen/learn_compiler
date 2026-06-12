# Research: sources/newlib-cygwin/newlib/libc/stdio/vdiprintf.c

## Purpose

`vdiprintf.c` implements integer-only descriptor-based formatted output for `va_list` callers. It formats into a temporary string and writes the resulting bytes to a file descriptor.

## Important APIs and Data Structures

- `_vdiprintf_r(struct _reent *, int, const char *, va_list)` is the implementation.
- `vdiprintf(int, const char *, va_list)` is the public wrapper.
- `char buf[512]` is the stack fast path.
- `size_t n` is both initial capacity and formatted length after `_vasniprintf_r()`.

## Control Flow

The implementation initializes small reent state, then calls `_vasniprintf_r()` with the stack buffer and its size. If formatting fails, it returns `-1`. Otherwise it writes exactly the reported length to `fd` with `_write_r()`. If the formatter returned a heap allocation rather than the stack buffer, `_free_r()` releases it after the write. The return value is the `_write_r()` result, not necessarily the formatted length.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `stdlib.h`, `unistd.h`, `stdarg.h`, and `local.h`. It calls `_REENT_SMALL_CHECK_INIT`, `_vasniprintf_r`, `_write_r`, and `_free_r`.

## Integration Points

This is the descriptor equivalent of integer-only `viprintf`/`vsiprintf` paths. It depends on `vasniprintf.c` for allocation and on the system write wrapper for final output.

## Risks

Partial writes are returned directly; the function does not retry until all bytes are written. Formatting and writing errors are both collapsed into negative-style results but come from different layers. Stack output avoids allocation only when the formatted result fits in 512 bytes.

## Test and Build Signals

Runtime signals include small output using the stack buffer, large output allocating and freeing heap memory, propagation of write failures, and integer-only format handling. Build signals include `_REENT_ONLY` wrapper selection and linkage to `_vasniprintf_r()`.

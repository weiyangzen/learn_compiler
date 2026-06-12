# Research: sources/newlib-cygwin/newlib/libc/stdio/vasniprintf.c

## Purpose

`vasniprintf.c` implements the integer-only reallocating bounded string printer. It accepts an optional existing buffer and length pointer, formats with `va_list`, and returns the resulting buffer pointer.

## Important APIs and Data Structures

- `_vasniprintf_r(struct _reent *, char *, size_t *, const char *, va_list)` is the reentrant implementation.
- `vasniprintf(char *, size_t *, const char *, va_list)` is the public wrapper.
- A synthetic `FILE f` represents the output string stream.
- `__SOPT` marks caller-supplied storage that may grow; `__SMBF` marks malloc-managed storage.

## Control Flow

The function reads `*lenp`. If `buf` and `len` are nonzero, it configures the string stream to start with that storage while allowing larger allocation. Otherwise it starts as a zero-length malloc-backed stream. It rejects lengths above `INT_MAX` with `EOVERFLOW`, because `FILE._bf._size` is signed. `_svfiprintf_r()` performs integer-only formatting. On success, `*lenp` receives the formatted length, the output is NUL-terminated at `f._p`, and the buffer base is returned.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `stdarg.h`, `limits.h`, `errno.h`, and `local.h`. It depends directly on `_svfiprintf_r()` and `_REENT_ERRNO`.

## Integration Points

`vdiprintf.c` uses this API with a 512-byte stack buffer before writing to a file descriptor. The file mirrors `vasnprintf.c` but selects the integer-only formatting engine.

## Risks

Length truncation is guarded only at entry; internal formatter return values still need to fit in `int`. Callers must respect that the returned pointer may differ from the input buffer and must free it when appropriate. Failure returns `NULL` without updating `*lenp`.

## Test and Build Signals

Runtime signals include in-place formatting for small outputs, heap growth for larger outputs, `EOVERFLOW` for excessive input length, correct returned length excluding the terminator, and integer-only behavior. Build signals include `_REENT_ONLY` wrapper selection.

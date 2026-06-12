# Research: sources/newlib-cygwin/newlib/libc/stdio/vsiscanf.c

## Purpose

`vsiscanf.c` implements integer-only scanning from a NUL-terminated string using a `va_list`. It is the `iscanf` counterpart to `vsscanf.c`.

## Important APIs and Data Structures

- `_vsiscanf_r(struct _reent *, const char *, const char *, va_list)` is the implementation.
- `vsiscanf(const char *, const char *, va_list)` is the public wrapper.
- A synthetic read-only string `FILE f` is configured with `__SRD | __SSTR`.
- `f._read = __seofread` marks no backing file input beyond the string.

## Control Flow

The implementation initializes `f._bf._base` and `f._p` to the input string, sets both buffer size and readable count from `strlen(str)`, clears ungetc and line-buffer bases, marks the file descriptor as `-1`, and calls `__ssvfiscanf_r()` for string-only integer scanning.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `string.h`, `stdarg.h`, and `local.h`. It uses `strlen`, `__seofread`, and `__ssvfiscanf_r`.

## Integration Points

This file is the memory-input wrapper for the integer-only scanner emitted from `vfscanf.c` in string-only mode. It parallels `vsscanf.c`.

## Risks

The synthetic `FILE` fields must match what the string scanner expects, especially `_r`, `_p`, `_ub`, and `_lb`. The input length is computed with `strlen`, so embedded NUL bytes terminate the scanable input.

## Test and Build Signals

Runtime signals include correct scanning from string input, proper EOF at string end, pushback within the synthetic stream, assignment counts, and integer-only conversion behavior. Build signals include availability of `__ssvfiscanf_r()`.

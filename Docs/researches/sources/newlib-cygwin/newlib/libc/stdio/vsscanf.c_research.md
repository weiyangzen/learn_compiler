# Research: sources/newlib-cygwin/newlib/libc/stdio/vsscanf.c

## Purpose

`vsscanf.c` implements full-format scanning from a NUL-terminated string using a `va_list`. It adapts string input to the shared `vfscanf.c` scanner through a synthetic `FILE`.

## Important APIs and Data Structures

- `_vsscanf_r(struct _reent *, const char *, const char *, va_list)` is the implementation.
- `vsscanf(const char *, const char *, va_list)` is the public wrapper.
- Under `_NANO_FORMATTED_IO`, `vsiscanf` and `_vsiscanf_r` alias here.
- The synthetic `FILE f` uses `__SRD | __SSTR`, `_read = __seofread`, and `_file = -1`.

## Control Flow

The function initializes the stream buffer base/current pointer to the input string, sets the readable count to `strlen(str)`, clears ungetc and line-buffer bases, and invokes `__ssvfscanf_r()`. The string scanner consumes from memory and returns the standard scanf assignment count or EOF.

## Dependencies

The file depends on `_ansi.h`, `reent.h`, `stdio.h`, `string.h`, `stdarg.h`, and `local.h`. It uses `strlen`, `__seofread`, `__ssvfscanf_r`, and optional alias attributes.

## Integration Points

This file connects public `vsscanf` to the string-only scanner specialization in `vfscanf.c`. It parallels `vsiscanf.c` for integer-only scanning.

## Risks

The synthetic stream must satisfy all assumptions of `__ssvfscanf_r()`, including pushback state. Embedded NUL bytes are not scanable because length is computed by `strlen`. Nano aliasing can collapse integer-only names onto this full scanner.

## Test and Build Signals

Runtime signals include correct scanning from memory strings, EOF at string end, assignment suppression and counts, numeric/string/scanset conversions, and pushback behavior. Build signals include string-only scanner linkage and nano aliases.

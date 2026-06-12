# Research: sources/uclibc-ng/libc/stdio/_fwrite.c

## Purpose
Implements buffered byte writes on top of `__stdio_WRITE`.

## Important APIs/Data Structures
`__stdio_fwrite(const unsigned char *buffer, size_t bytes, FILE *stream)` accepts bytes into a stream buffer or writes through directly.

## Control Flow
For buffered streams it handles fake `vsnprintf`, copies when enough space exists, flushes line buffers when newlines appear, commits a full buffer, and falls back to raw write.

## Dependencies
Depends on `_stdio.h`, `memcpy`, `memchr/memrchr`, `and the buffer macros from _stdio.h`.

## Integration Points
Primary internal output primitive used by `vfprintf`, `fputs`, wide conversion output, and wrappers that need unlocked writes.

## Risks
Line-buffer newline rollback and fake stream behavior are risk points; return value means bytes accepted, not necessarily physically written.

## Test/Build Signals
Tests should cover full-buffer, line-buffer newline, no-buffer, fake vsnprintf, and commit failure cases.

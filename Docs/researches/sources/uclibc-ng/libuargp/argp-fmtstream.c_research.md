# Research: sources/uclibc-ng/libuargp/argp-fmtstream.c

## Purpose

`argp-fmtstream.c` implements buffered word-wrapping and truncating output streams used by argp help formatting when linewrap support is unavailable.

## Important APIs/Data Structures

Important APIs are `__argp_make_fmtstream`, `__argp_fmtstream_free`, `__argp_fmtstream_update`, `__argp_fmtstream_ensure`, and `__argp_fmtstream_printf`. The key data structure is `struct argp_fmtstream` from `argp-fmtstream.h` with margins, buffer pointers, and current column state.

## Control Flow

`__argp_make_fmtstream` allocates and initializes a stream buffer. Writes append to the buffer through inline helpers in the header. `__argp_fmtstream_update` scans buffered text, inserts left margins, wraps words at the right margin or truncates beyond it, and flushes when needed. `__argp_fmtstream_ensure` flushes or grows the buffer. `__argp_fmtstream_free` updates, flushes remaining bytes, and frees storage.

## Dependencies

It depends on stdio, allocation, string, errno, varargs, ctype, optional libio/wide-output support, and `argp-fmtstream.h`.

## Integration Points

Argp help generation uses this stream layer to produce wrapped usage and option text without relying on glibc's `line_wrap_stream`.

## Risks

Risks include buffer pointer arithmetic errors, incorrect handling of long words, partial writes, margin changes while buffered text is pending, and disabled weak aliases in uClibc's local configuration.

## Test/Build Signals

Tests should format long option descriptions, indentation changes, truncation mode, long unbreakable words, allocation failure, and output flushing on free.

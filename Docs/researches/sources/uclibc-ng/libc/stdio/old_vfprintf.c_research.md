# Research: sources/uclibc-ng/libc/stdio/old_vfprintf.c

## Purpose

`sources/uclibc-ng/libc/stdio/old_vfprintf.c` is the older standalone formatted-output engine retained for configurations or historical comparison.

## Important APIs/Data Structures

Visible functions are `_outnstr`, `putc_unlocked_sprintf`, `_charpad`, `_fp_out_narrow`, `vfprintf; compile-time selectors are __UCLIBC_HAS_FLOATS__`, `WANT_FLOAT_ERROR`, `WANT_GNU_ERRNO`, `WANT_GNU_ERRNO`, `PUTC`, `OUTNSTR`, `_outnstr`, `PUTC`, `OUTNSTR`, `PDS`, `PDS`, `PDS`, `SS`, `SS`, `SS`, `IMS`, `IMS`, `IMS; aliases/visibility entries are vfprintf. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Key structures are FILE`, `va_list`, format strings, output cookies for memory/string variants, and extension tables where enabled.

## Control Flow

The engine walks the format string, emits literal spans, parses flags/width/precision/length modifiers, formats integers, strings, pointers, and optionally floating-point values, then writes through putc/out-string callbacks to the target stream.

## Dependencies

Depends on `_stdio.h`, `stdarg.h`, integer-to-string helpers, ctype/string/errno support, optional float configuration, and GNU extension conditionals.

## Integration Points

Integrates with the public formatted-output ABI, hidden libc calls from other subsystems, memory stream helpers, file descriptor output, and optional GNU printf-extension registration.

## Risks

Risks include format parser ABI compatibility, va_list lifetime mistakes, buffer termination and truncation semantics, integer overflow in output counts, extension hook safety, and wide/narrow orientation conflicts.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.

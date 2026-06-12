# Research: sources/uclibc-ng/libc/stdio/ftello.c

## Purpose

`sources/uclibc-ng/libc/stdio/ftello.c` handles file-position operations for stdio streams, including large-file aliases where selected.

## Important APIs/Data Structures

Visible functions are `FTELL; compile-time selectors are FTELL`, `OFFSET_TYPE; aliases/visibility entries are ftello64`, `ftell`, `ftell,ftello. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. Important data structures are FILE`, `fpos_t or fpos64_t`, `__offmax_t`, stream mode flags, buffer cursors, unget state, and optional multibyte conversion state.

## Control Flow

The code validates `whence` where applicable, locks the stream, flushes pending write buffers before seeking, adjusts the logical position for unread or buffered data, calls the internal seek primitive, clears read/write/EOF/unget state after successful repositioning, and unlocks. Narrow wrappers delegate to 64-bit implementations and check overflow.

## Dependencies

Depends on `_stdio.h`, `__SEEK`, `__stdio_adjust_position`, `buffer reset macros`, `errno values such as EINVAL and EOVERFLOW`, and feature macros for large-file and wchar state.

## Integration Points

Integrates with `fseek`, `fseeko`, `ftell`, `ftello`, `fgetpos`, `fsetpos`, `rewind`, append-mode writes, and every stdio routine that relies on coherent buffer positions.

## Risks

Risks include losing buffered data, misreporting positions in append mode, overflowing legacy `long` offsets, leaving stale ungetc/wide state, or failing to flush writes before repositioning.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.

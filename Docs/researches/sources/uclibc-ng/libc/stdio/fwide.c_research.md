# Research: sources/uclibc-ng/libc/stdio/fwide.c

## Purpose

`sources/uclibc-ng/libc/stdio/fwide.c` implements stream orientation queries and transitions for byte versus wide-character I/O.

## Important APIs/Data Structures

Visible functions are `fwide`; compile-time selectors are `none`; aliases/visibility entries are `none`. Important data structures referenced by this file include the public ABI types implied by the function family and any internal state exposed through included implementation headers. The central state is the orientation bits in `FILE->__modeflags`, with requested orientation represented by the signed `mode` argument.

## Control Flow

The function validates the stream, optionally transitions an unoriented stream toward narrow or wide mode, and returns a positive, negative, or zero value describing the resulting orientation.

## Dependencies

Depends on `_stdio.h`, stream validation, orientation flag macros, and wchar configuration.

## Integration Points

Integrates with wide I/O functions such as `fputwc`, `fgetwc`, `fwprintf`, and byte I/O functions that must reject or preserve incompatible orientation.

## Risks

Risks are mixed byte/wide I/O behavior and incorrect orientation changes after data has already been transferred; those bugs are user-visible and can corrupt conversion state.

## Test/Build Signals

Build the selected stdio objects under threaded and non-threaded uClibc configurations where applicable. Exercise libc stdio tests for EOF/error returns, buffering, stream orientation, alias availability, and large-file or wchar feature gates.

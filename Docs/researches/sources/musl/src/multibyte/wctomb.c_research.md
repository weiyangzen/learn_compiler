# Research: sources/musl/src/multibyte/wctomb.c

## Purpose
- Implements musl's `wctomb` support for convert wchar_t to multibyte bytes.
- Source shape: `.c` file with 8 lines and 122 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `wctomb`.
- Direct includes: `stdlib.h`, `wchar.h`.

## Control flow
- The conversion path tracks an mbstate_t-style partial code unit, accepts ASCII as a fast path, and reports incomplete or invalid byte sequences with standard return codes.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `wcrtomb`.

## Dependencies
- `stdlib.h` provides the public POSIX/C interfaces and constants referenced here.
- `wchar.h` provides the public POSIX/C interfaces and constants referenced here.
- Body-level dependencies/calls detected: `wcrtomb`.

## Integration points
- Integrated with wchar and multibyte conversion APIs; shared decoder state and locale-dependent MB_CUR_MAX behavior connect these files together.
- Symbol-level integration centers on `wctomb`.

## Risks
- Stateful conversion bugs can corrupt mbstate_t, mishandle incomplete UTF-8 sequences, or report the wrong byte count/error for EILSEQ cases.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: exercise ASCII, valid multibyte sequences, incomplete input, invalid continuations, state reset, and NULL destination/source cases.

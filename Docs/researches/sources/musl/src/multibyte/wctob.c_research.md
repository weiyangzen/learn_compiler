# Research: sources/musl/src/multibyte/wctob.c

## Purpose
- Implements musl's `wctob` support for convert wide character to single byte when possible.
- Source shape: `.c` file with 11 lines and 206 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `wctob`.
- Direct includes: `wchar.h`, `stdio.h`, `stdlib.h`, `internal.h`.

## Control flow
- The conversion path tracks an mbstate_t-style partial code unit, accepts ASCII as a fast path, and reports incomplete or invalid byte sequences with standard return codes.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `IS_CODEUNIT`.

## Dependencies
- `wchar.h` provides the public POSIX/C interfaces and constants referenced here.
- `stdio.h` is included directly by this source.
- `stdlib.h` provides the public POSIX/C interfaces and constants referenced here.
- `internal.h` is included directly by this source.
- Body-level dependencies/calls detected: `IS_CODEUNIT`.

## Integration points
- Integrated with wchar and multibyte conversion APIs; shared decoder state and locale-dependent MB_CUR_MAX behavior connect these files together.
- Symbol-level integration centers on `wctob`.

## Risks
- Stateful conversion bugs can corrupt mbstate_t, mishandle incomplete UTF-8 sequences, or report the wrong byte count/error for EILSEQ cases.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: exercise ASCII, valid multibyte sequences, incomplete input, invalid continuations, state reset, and NULL destination/source cases.

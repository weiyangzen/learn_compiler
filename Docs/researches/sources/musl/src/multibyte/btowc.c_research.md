# Research: sources/musl/src/multibyte/btowc.c

## Purpose
- Implements musl's `btowc` support for convert one byte to wide character.
- Source shape: `.c` file with 10 lines and 201 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `btowc`.
- Direct includes: `stdio.h`, `wchar.h`, `stdlib.h`, `internal.h`.

## Control flow
- The conversion path tracks an mbstate_t-style partial code unit, accepts ASCII as a fast path, and reports incomplete or invalid byte sequences with standard return codes.
- Notable calls or callees in the body: `CODEUNIT`.

## Dependencies
- `stdio.h` is included directly by this source.
- `wchar.h` provides the public POSIX/C interfaces and constants referenced here.
- `stdlib.h` provides the public POSIX/C interfaces and constants referenced here.
- `internal.h` is included directly by this source.
- Body-level dependencies/calls detected: `CODEUNIT`.

## Integration points
- Integrated with wchar and multibyte conversion APIs; shared decoder state and locale-dependent MB_CUR_MAX behavior connect these files together.
- Symbol-level integration centers on `btowc`.

## Risks
- Stateful conversion bugs can corrupt mbstate_t, mishandle incomplete UTF-8 sequences, or report the wrong byte count/error for EILSEQ cases.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: exercise ASCII, valid multibyte sequences, incomplete input, invalid continuations, state reset, and NULL destination/source cases.

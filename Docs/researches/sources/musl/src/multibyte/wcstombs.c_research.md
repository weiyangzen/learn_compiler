# Research: sources/musl/src/multibyte/wcstombs.c

## Purpose
- Implements musl's `wcstombs` support for convert wide string to multibyte string.
- Source shape: `.c` file with 7 lines and 168 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `wcstombs`, `wcsrtombs`.
- Direct includes: `stdlib.h`, `wchar.h`.

## Control flow
- The conversion path tracks an mbstate_t-style partial code unit, accepts ASCII as a fast path, and reports incomplete or invalid byte sequences with standard return codes.

## Dependencies
- `stdlib.h` provides the public POSIX/C interfaces and constants referenced here.
- `wchar.h` provides the public POSIX/C interfaces and constants referenced here.

## Integration points
- Integrated with wchar and multibyte conversion APIs; shared decoder state and locale-dependent MB_CUR_MAX behavior connect these files together.
- Symbol-level integration centers on `wcstombs`, `wcsrtombs`.

## Risks
- Stateful conversion bugs can corrupt mbstate_t, mishandle incomplete UTF-8 sequences, or report the wrong byte count/error for EILSEQ cases.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: exercise ASCII, valid multibyte sequences, incomplete input, invalid continuations, state reset, and NULL destination/source cases.

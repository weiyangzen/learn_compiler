# Research: sources/musl/src/multibyte/mbsinit.c

## Purpose
- Implements musl's `mbsinit` support for test conversion state for initial state.
- Source shape: `.c` file with 6 lines and 90 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `mbsinit`.
- Direct includes: `wchar.h`.

## Control flow
- The conversion path tracks an mbstate_t-style partial code unit, accepts ASCII as a fast path, and reports incomplete or invalid byte sequences with standard return codes.

## Dependencies
- `wchar.h` provides the public POSIX/C interfaces and constants referenced here.

## Integration points
- Integrated with wchar and multibyte conversion APIs; shared decoder state and locale-dependent MB_CUR_MAX behavior connect these files together.
- Symbol-level integration centers on `mbsinit`.

## Risks
- Stateful conversion bugs can corrupt mbstate_t, mishandle incomplete UTF-8 sequences, or report the wrong byte count/error for EILSEQ cases.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: exercise ASCII, valid multibyte sequences, incomplete input, invalid continuations, state reset, and NULL destination/source cases.

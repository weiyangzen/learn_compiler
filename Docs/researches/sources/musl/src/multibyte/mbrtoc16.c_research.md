# Research: sources/musl/src/multibyte/mbrtoc16.c

## Purpose
- Implements musl's `mbrtoc16` support for decode multibyte input to UTF-16 code units.
- Source shape: `.c` file with 30 lines and 726 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `mbrtoc16`.
- Direct includes: `uchar.h`, `wchar.h`.

## Control flow
- The conversion path tracks an mbstate_t-style partial code unit, accepts ASCII as a fast path, and reports incomplete or invalid byte sequences with standard return codes.
- Detected flow features: conditional branches, for-loops.
- Notable calls or callees in the body: `mbrtowc`.

## Dependencies
- `uchar.h` is included directly by this source.
- `wchar.h` provides the public POSIX/C interfaces and constants referenced here.
- Body-level dependencies/calls detected: `mbrtowc`.

## Integration points
- Integrated with wchar and multibyte conversion APIs; shared decoder state and locale-dependent MB_CUR_MAX behavior connect these files together.
- Symbol-level integration centers on `mbrtoc16`.

## Risks
- Stateful conversion bugs can corrupt mbstate_t, mishandle incomplete UTF-8 sequences, or report the wrong byte count/error for EILSEQ cases.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: exercise ASCII, valid multibyte sequences, incomplete input, invalid continuations, state reset, and NULL destination/source cases.

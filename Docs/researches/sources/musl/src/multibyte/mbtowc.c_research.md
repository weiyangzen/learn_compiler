# Research: sources/musl/src/multibyte/mbtowc.c

## Purpose
- Implements musl's `mbtowc` support for convert one multibyte character to wchar_t.
- Source shape: `.c` file with 47 lines and 970 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `mbtowc`.
- Direct includes: `stdlib.h`, `wchar.h`, `errno.h`, `internal.h`.

## Control flow
- The conversion path tracks an mbstate_t-style partial code unit, accepts ASCII as a fast path, and reports incomplete or invalid byte sequences with standard return codes.
- Detected flow features: conditional branches, goto-based error or loop exits, errno updates.
- Notable calls or callees in the body: `CODEUNIT`, `OOB`.

## Dependencies
- `stdlib.h` provides the public POSIX/C interfaces and constants referenced here.
- `wchar.h` provides the public POSIX/C interfaces and constants referenced here.
- `errno.h` provides the public POSIX/C interfaces and constants referenced here.
- `internal.h` is included directly by this source.
- Body-level dependencies/calls detected: `CODEUNIT`, `OOB`.

## Integration points
- Integrated with wchar and multibyte conversion APIs; shared decoder state and locale-dependent MB_CUR_MAX behavior connect these files together.
- Symbol-level integration centers on `mbtowc`.

## Risks
- Stateful conversion bugs can corrupt mbstate_t, mishandle incomplete UTF-8 sequences, or report the wrong byte count/error for EILSEQ cases.
- The file writes or depends on errno-visible behavior, so failure paths need exact errno preservation.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: exercise ASCII, valid multibyte sequences, incomplete input, invalid continuations, state reset, and NULL destination/source cases.

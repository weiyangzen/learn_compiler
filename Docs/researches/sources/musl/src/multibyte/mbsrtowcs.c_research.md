# Research: sources/musl/src/multibyte/mbsrtowcs.c

## Purpose
- Implements musl's `mbsrtowcs` support for convert a multibyte string to wide chars.
- Source shape: `.c` file with 120 lines and 2167 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `mbsrtowcs`.
- Direct includes: `stdint.h`, `wchar.h`, `errno.h`, `string.h`, `stdlib.h`, `internal.h`.

## Control flow
- The conversion path tracks an mbstate_t-style partial code unit, accepts ASCII as a fast path, and reports incomplete or invalid byte sequences with standard return codes.
- Detected flow features: conditional branches, for-loops, while-loops, goto-based error or loop exits, errno updates.
- Notable calls or callees in the body: `strlen`, `CODEUNIT`, `__attribute__`, `OOB`.

## Dependencies
- `stdint.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `wchar.h` provides the public POSIX/C interfaces and constants referenced here.
- `errno.h` provides the public POSIX/C interfaces and constants referenced here.
- `string.h` provides the public POSIX/C interfaces and constants referenced here.
- `stdlib.h` provides the public POSIX/C interfaces and constants referenced here.
- `internal.h` is included directly by this source.
- Body-level dependencies/calls detected: `strlen`, `CODEUNIT`, `__attribute__`, `OOB`.

## Integration points
- Integrated with wchar and multibyte conversion APIs; shared decoder state and locale-dependent MB_CUR_MAX behavior connect these files together.
- Symbol-level integration centers on `mbsrtowcs`.

## Risks
- Stateful conversion bugs can corrupt mbstate_t, mishandle incomplete UTF-8 sequences, or report the wrong byte count/error for EILSEQ cases.
- The file writes or depends on errno-visible behavior, so failure paths need exact errno preservation.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: exercise ASCII, valid multibyte sequences, incomplete input, invalid continuations, state reset, and NULL destination/source cases.

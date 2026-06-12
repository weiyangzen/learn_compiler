# Research: sources/musl/src/internal/floatscan.c

## Purpose
Implements the shared floating-point scanner used by scanf/strtod-style parsers, covering decimal and hexadecimal input, rounding, overflow, underflow, and long-double variants.

## Important APIs/Data Structures
The primary C symbols defined here are `scanexp`, `decfloat`, `hexfloat`, `__floatscan`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are `LD_B1B_DIG`, `LD_B1B_MAX`, `KMAX`, `MASK`. The file has 508 source lines, so its build footprint is large within this subset.

## Control Flow
The scanner consumes bytes through the `shgetc` interface, tracks signs/base/exponents or mantissa chunks, pushes back the first non-consumed byte, and reports range or syntax errors through `errno`. Stream helpers visible here include `shgetc`, `shunget`, `shlim`.

## Dependencies
Direct includes: `stdint.h`, `stdio.h`, `math.h`, `float.h`, `limits.h`, `errno.h`, `ctype.h`, `shgetc.h`, `floatscan.h`.

## Integration Points
Used by multiple libc subsystems as private infrastructure; consumers rely on hidden symbols, inline helpers, or shared structure layout rather than public ABI exposure. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Parser overflow, pushback, and rounding edge cases affect many public conversion APIs.

## Test/Build Signals
Build all dependent libc objects and run subsystem tests that exercise these private helpers through public APIs.

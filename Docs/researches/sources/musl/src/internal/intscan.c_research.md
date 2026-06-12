# Research: sources/musl/src/internal/intscan.c

## Purpose
Implements the shared integer scanner used by scanf/strto*-style parsers, covering base detection, sign handling, overflow limits, and stream pushback.

## Important APIs/Data Structures
The primary C symbols defined here are `__intscan`. Weak aliases visible in the source are none visible in this file. Important compile-time helpers/macros are none visible in this file. The file has 101 source lines, so its build footprint is medium within this subset.

## Control Flow
The scanner consumes bytes through the `shgetc` interface, tracks signs/base/exponents or mantissa chunks, pushes back the first non-consumed byte, and reports range or syntax errors through `errno`. Stream helpers visible here include `shgetc`, `shunget`, `shlim`.

## Dependencies
Direct includes: `limits.h`, `errno.h`, `ctype.h`, `shgetc.h`.

## Integration Points
Used by multiple libc subsystems as private infrastructure; consumers rely on hidden symbols, inline helpers, or shared structure layout rather than public ABI exposure. The report is based only on this assigned source file's visible implementation and include list.

## Risks
Parser overflow, pushback, and rounding edge cases affect many public conversion APIs.

## Test/Build Signals
Build all dependent libc objects and run subsystem tests that exercise these private helpers through public APIs.

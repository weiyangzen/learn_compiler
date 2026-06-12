# Research: sources/uclibc-ng/libc/string/i386/memmove.c

## Purpose
This file provides the C implementation for `memmove in the i386 string area. In libc terms`, `memmove copies a byte range while preserving behavior for overlapping source and destination ranges; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. For i386`, `the C body relies heavily on inline assembly exposed by the local i386 string.h` layer.

## Important APIs/Data Structures
- C functions defined: `main`.
- Exported/visibility symbols and aliases: `memmove`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`.
- Included interfaces: `string.h`.
- Primary contract: `memmove` copies a byte range while preserving behavior for overlapping source and destination ranges.

## Control Flow
- The branch point is the relative source/destination address: non-overlap or forward-safe cases copy low to high, while destructive overlap copies high to low.

## Dependencies
- `string.h` include.
- preprocessor guard `memmove`.

## Integration Points
- Publishes or helps publish the libc `memmove` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `i386`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Inline x86 assembly constraints can be miscompiled if compiler assumptions, clobbers, or inlining expectations change.

## Test/Build Signals
- Source size signal: `71` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

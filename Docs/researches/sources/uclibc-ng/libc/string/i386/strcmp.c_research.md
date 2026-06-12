# Research: sources/uclibc-ng/libc/string/i386/strcmp.c

## Purpose
This file provides the C implementation for `strcmp in the i386 string area. In libc terms`, `strcmp compares two NUL-terminated byte strings lexicographically; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. For i386`, `the C body relies heavily on inline assembly exposed by the local i386 string.h` layer.

## Important APIs/Data Structures
- C functions defined: `strcmp`.
- Exported/visibility symbols and aliases: `strcmp`, `strcoll`.
- Preprocessor/assembler helper macros referenced include `strong_alias`, `libc_hidden_def`.
- Included interfaces: `string.h`.
- Primary contract: `strcmp` compares two NUL-terminated byte strings lexicographically.

## Control Flow
- The loop loads from both strings, exits on mismatch or NUL, and returns the unsigned-byte difference/order.

## Dependencies
- `string.h` include.
- preprocessor guard `__UCLIBC_HAS_LOCALE__`.

## Integration Points
- Publishes or helps publish the libc `strcmp` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `i386`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Defines aliases so related public names share one implementation body.

## Risks
- Results must be based on unsigned-byte ordering, not signed char behavior or word-endian artifacts.
- Inline x86 assembly constraints can be miscompiled if compiler assumptions, clobbers, or inlining expectations change.

## Test/Build Signals
- Source size signal: `59` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

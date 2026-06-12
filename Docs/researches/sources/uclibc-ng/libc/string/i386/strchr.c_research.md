# Research: sources/uclibc-ng/libc/string/i386/strchr.c

## Purpose
This file provides the C implementation for `strchr in the i386 string area. In libc terms`, `strchr finds the first occurrence of a character in a NUL-terminated string; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. For i386`, `the C body relies heavily on inline assembly exposed by the local i386 string.h` layer.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `strchr`.
- Preprocessor/assembler helper macros referenced include `strong_alias`, `libc_hidden_def`.
- Included interfaces: `string.h`.
- Primary contract: `strchr` finds the first occurrence of a character in a NUL-terminated string.

## Control Flow
- The scan checks bytes until it finds the requested character or the string terminator.

## Dependencies
- `string.h` include.
- preprocessor guard `__UCLIBC_SUSV3_LEGACY__`.

## Integration Points
- Publishes or helps publish the libc `strchr` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `i386`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Defines aliases so related public names share one implementation body.

## Risks
- NUL-termination, empty strings, delimiter handling, and buffer ownership are the main edge cases.
- Inline x86 assembly constraints can be miscompiled if compiler assumptions, clobbers, or inlining expectations change.

## Test/Build Signals
- Source size signal: `58` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

# Research: sources/uclibc-ng/libc/string/i386/strnlen.c

## Purpose
This file provides the C implementation for `strnlen in the i386 string area. In libc terms`, `strnlen counts bytes before NUL but caps the result at a maximum length; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. For i386`, `the C body relies heavily on inline assembly exposed by the local i386 string.h` layer.

## Important APIs/Data Structures
- C functions defined: `strnlen`, `main`.
- Exported/visibility symbols and aliases: `strnlen`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`.
- Included interfaces: `string.h`.
- Primary contract: `strnlen` counts bytes before NUL but caps the result at a maximum length.

## Control Flow
- The control flow is a compact libc primitive loop with setup, repeated byte/word operations, and an exit path that returns the API-mandated value.

## Dependencies
- `string.h` include.
- preprocessor guard `__USE_GNU`.
- preprocessor guard `strnlen`.

## Integration Points
- Publishes or helps publish the libc `strnlen` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `i386`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Availability is controlled by feature-test macros, so the public symbol only appears for the requested standards namespace.

## Risks
- NUL-termination, empty strings, delimiter handling, and buffer ownership are the main edge cases.
- Inline x86 assembly constraints can be miscompiled if compiler assumptions, clobbers, or inlining expectations change.

## Test/Build Signals
- Source size signal: `75` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

# Research: sources/uclibc-ng/libc/string/i386/strlen.c

## Purpose
This file provides the C implementation for `strlen in the i386 string area. In libc terms`, `strlen counts bytes before the first NUL terminator; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. For i386`, `the C body relies heavily on inline assembly exposed by the local i386 string.h` layer.

## Important APIs/Data Structures
- C functions defined: `strlen`.
- Exported/visibility symbols and aliases: `strlen`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`.
- Included interfaces: `string.h`.
- Primary contract: `strlen` counts bytes before the first NUL terminator.

## Control Flow
- The loop advances through bytes or aligned words until it detects a NUL byte, then returns the distance from the original pointer.

## Dependencies
- `string.h` include.

## Integration Points
- Publishes or helps publish the libc `strlen` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `i386`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- NUL-termination, empty strings, delimiter handling, and buffer ownership are the main edge cases.
- Inline x86 assembly constraints can be miscompiled if compiler assumptions, clobbers, or inlining expectations change.

## Test/Build Signals
- Source size signal: `48` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

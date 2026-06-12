# Research: sources/uclibc-ng/libc/string/generic/strlen.c

## Purpose
This file provides the C implementation for `strlen in the generic string area. In libc terms`, `strlen` counts bytes before the first NUL terminator; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. As a generic source, it is also the semantic reference for architecture implementations that provide optimized replacements.

## Important APIs/Data Structures
- C functions defined: `strlen`.
- Exported/visibility symbols and aliases: `strlen`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_weak`.
- Included interfaces: `string.h`, `stdlib.h`.
- Primary contract: `strlen` counts bytes before the first NUL terminator.

## Control Flow
- The loop advances through bytes or aligned words until it detects a NUL byte, then returns the distance from the original pointer. The generic implementation adds alignment probes and word-at-a-time detection to avoid pure byte loops for larger inputs.

## Dependencies
- `string.h` include.
- `stdlib.h` include.

## Integration Points
- Publishes or helps publish the libc `strlen` entry point used by application code and by other libc routines.
- Acts as a portable fallback and behavior reference when an architecture directory does not override the function.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- NUL-termination, empty strings, delimiter handling, and buffer ownership are the main edge cases.

## Test/Build Signals
- Source size signal: `132` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

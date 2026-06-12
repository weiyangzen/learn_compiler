# Research: sources/uclibc-ng/libc/string/generic/strsep.c

## Purpose
This file provides the C implementation for `strsep in the generic string area. In libc terms`, `strsep` splits a mutable string pointer at delimiter bytes; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. As a generic source, it is also the semantic reference for architecture implementations that provide optimized replacements.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `strsep`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`.
- Included interfaces: `string.h`.
- Primary contract: `strsep` splits a mutable string pointer at delimiter bytes.

## Control Flow
- The function updates the caller save pointer around delimiters and returns each token start.

## Dependencies
- `string.h` include.
- preprocessor guard `__USE_BSD`.

## Integration Points
- Publishes or helps publish the libc `strsep` entry point used by application code and by other libc routines.
- Acts as a portable fallback and behavior reference when an architecture directory does not override the function.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- NUL-termination, empty strings, delimiter handling, and buffer ownership are the main edge cases.

## Test/Build Signals
- Source size signal: `67` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

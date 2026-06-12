# Research: sources/uclibc-ng/libc/string/generic/strcmp.c

## Purpose
This file provides the C implementation for `strcmp in the generic string area. In libc terms`, `strcmp` compares two NUL-terminated byte strings lexicographically; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. As a generic source, it is also the semantic reference for architecture implementations that provide optimized replacements.

## Important APIs/Data Structures
- C functions defined: `strcmp`.
- Exported/visibility symbols and aliases: `strcmp`, `strcoll`.
- Preprocessor/assembler helper macros referenced include `strong_alias`, `libc_hidden_def`, `libc_hidden_weak`.
- Included interfaces: `string.h`, `memcopy.h`.
- Primary contract: `strcmp` compares two NUL-terminated byte strings lexicographically.

## Control Flow
- The loop loads from both strings, exits on mismatch or NUL, and returns the unsigned-byte difference/order.

## Dependencies
- `string.h` include.
- `memcopy.h` include.
- preprocessor guard `__UCLIBC_HAS_LOCALE__`.

## Integration Points
- Publishes or helps publish the libc `strcmp` entry point used by application code and by other libc routines.
- Acts as a portable fallback and behavior reference when an architecture directory does not override the function.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Defines aliases so related public names share one implementation body.

## Risks
- Results must be based on unsigned-byte ordering, not signed char behavior or word-endian artifacts.

## Test/Build Signals
- Source size signal: `47` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

# Research: sources/uclibc-ng/libc/string/bcopy.c

## Purpose
This file provides the C implementation for `bcopy in the top-level string area. In libc terms`, `bcopy` copies bytes from source to destination using legacy BSD argument order and overlap-safe memmove semantics; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions.

## Important APIs/Data Structures
- C functions defined: `bcopy`.
- Included interfaces: `string.h`.
- Primary contract: `bcopy` copies bytes from source to destination using legacy BSD argument order and overlap-safe memmove semantics.

## Control Flow
- This legacy interface has reversed source/destination arguments and must behave like memmove rather than memcpy when ranges overlap.

## Dependencies
- `string.h` include.
- preprocessor guard `__UCLIBC_SUSV3_LEGACY__`.
- preprocessor guard `1`.

## Integration Points
- Publishes or helps publish the libc `bcopy` entry point used by application code and by other libc routines.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.

## Test/Build Signals
- Source size signal: `34` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

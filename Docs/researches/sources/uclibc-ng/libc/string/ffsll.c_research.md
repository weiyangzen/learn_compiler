# Research: sources/uclibc-ng/libc/string/ffsll.c

## Purpose
This file provides the C implementation for `ffsll in the top-level string area. In libc terms`, `ffsll` returns the one-based index of the least significant set bit in a long long, or zero when no bit is set; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions.

## Important APIs/Data Structures
- C functions defined: `ffsll`.
- Included interfaces: `limits.h`, `string.h`.
- Primary contract: `ffsll` returns the one-based index of the least significant set bit in a long long, or zero when no bit is set.

## Control Flow
- The function checks the low word first and delegates to ffs for whichever half contains the first set bit.

## Dependencies
- `limits.h` include.
- `string.h` include.
- preprocessor guard `ULONG_MAX != UINT_MAX`.

## Integration Points
- Publishes or helps publish the libc `ffsll` entry point used by application code and by other libc routines.
- Defines aliases so related public names share one implementation body.

## Risks
- The primary risk is divergence from the standard libc contract while preserving the symbol name and ABI.

## Test/Build Signals
- Source size signal: `35` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

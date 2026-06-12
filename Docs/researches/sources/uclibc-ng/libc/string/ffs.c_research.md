# Research: sources/uclibc-ng/libc/string/ffs.c

## Purpose
This file provides the C implementation for `ffs in the top-level string area. In libc terms`, `ffs` returns the one-based index of the least significant set bit in an int, or zero when no bit is set; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions.

## Important APIs/Data Structures
- C functions defined: `ffs`.
- Exported/visibility symbols and aliases: `ffs`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`.
- Included interfaces: `limits.h`, `string.h`.
- Primary contract: `ffs` returns the one-based index of the least significant set bit in an int, or zero when no bit is set.

## Control Flow
- The function tests progressively wider bit groups, accumulating the bit-position offset before returning a one-based index.

## Dependencies
- `limits.h` include.
- `string.h` include.
- preprocessor guard `1`.
- preprocessor guard `UINT_MAX == 0xffffU`.
- preprocessor guard `UINT_MAX == 0xffffffffU`.
- preprocessor guard `ULONG_MAX == UINT_MAX`.

## Integration Points
- Publishes or helps publish the libc `ffs` entry point used by application code and by other libc routines.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Defines aliases so related public names share one implementation body.

## Risks
- The primary risk is divergence from the standard libc contract while preserving the symbol name and ABI.

## Test/Build Signals
- Source size signal: `55` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

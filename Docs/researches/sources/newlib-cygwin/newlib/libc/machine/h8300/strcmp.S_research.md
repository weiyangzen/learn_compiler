# Research: sources/newlib-cygwin/newlib/libc/machine/h8300/strcmp.S

## Purpose
Implements H8/300 `_strcmp`, with a streamlined H8SX version and a generic version using register aliases.

## Important APIs/Data Structures
Exports `_strcmp`. Uses source pointers in `er0/er1` or aliases `A0P/A1P`, temporary bytes in low registers, and returns the byte difference in `r0/er0`.

## Control Flow
H8SX loops loading from the first string, stops on NUL, compares with the second string, and sign-extends if needed. The generic path advances both pointers until mismatch or NUL, reloads the decisive bytes, zero-extends them manually, subtracts, and returns.

## Dependencies
Depends on `setarch.h`, `defines.h`, architecture macros, and `__INT_MAX__` for sign extension.

## Integration Points
Built by H8 `Makefile.inc` as the target libc `strcmp` implementation.

## Risks
Risks include unsigned-byte handling on an architecture without `EXTU.W`, pointer adjustment after mismatch, and 32-bit-int sign extension.

## Test/Build Signals
Tests should cover equal strings, prefixes, high-bit byte values, first-byte NUL, and all H8 variants.

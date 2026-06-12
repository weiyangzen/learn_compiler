# Research: sources/uclibc-ng/libc/string/csky/cskyv2/abiv2_strcmp.S

## Purpose
This file provides the `csky assembly implementation for strcmp. In libc terms`, `strcmp` compares two NUL-terminated byte strings lexicographically; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `Wstrcmp`, `Wstrcoll`.
- Local macros/constants: `Wstrcmp`, `Wstrcoll`.
- Preprocessor/assembler helper macros referenced include `strong_alias`, `Wstrcoll`, `libc_hidden_def`, `Wstrcmp`.
- Included interfaces: `endian.h`, `macro.S`.
- Primary contract: `strcmp` compares two NUL-terminated byte strings lexicographically.

## Control Flow
- The loop loads from both strings, exits on mismatch or NUL, and returns the unsigned-byte difference/order. The assembly exposes labels such as `Wstrcmp` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `endian.h` include.
- `macro.S` include.
- preprocessor guard `WANT_WIDE`.
- preprocessor guard `__CSKYBE__`.
- preprocessor guard `__UCLIBC_HAS_LOCALE__`.

## Integration Points
- Publishes or helps publish the libc `strcmp` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `csky`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Defines aliases so related public names share one implementation body.

## Risks
- Results must be based on unsigned-byte ordering, not signed char behavior or word-endian artifacts.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.
- Conditional ISA/ABI selection can produce correct code for one subtarget and broken code for another if guards drift.

## Test/Build Signals
- Source size signal: `175` lines in the listed source file.
- Build signal is successful assembly for the `csky target plus exported/hidden symbol resolution for Wstrcmp`, `Wstrcoll`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

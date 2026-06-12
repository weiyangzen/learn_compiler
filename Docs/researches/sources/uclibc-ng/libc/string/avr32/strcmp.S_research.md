# Research: sources/uclibc-ng/libc/string/avr32/strcmp.S

## Purpose
This file provides the `avr32 assembly implementation for strcmp. In libc terms`, `strcmp` compares two NUL-terminated byte strings lexicographically; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `strcmp`, `strcoll`.
- Local macros/constants: `s1`, `s2`, `len`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`, `len`, `strong_alias`, `s2`, `s1`.
- Included interfaces: `features.h`.
- Primary contract: `strcmp` compares two NUL-terminated byte strings lexicographically.

## Control Flow
- The loop loads from both strings, exits on mismatch or NUL, and returns the unsigned-byte difference/order. The assembly exposes labels such as `strcmp`, `.Lunaligned_s1`, `.Lunaligned_s2` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `features.h` include.
- preprocessor guard `__UCLIBC_HAS_LOCALE__`.

## Integration Points
- Publishes or helps publish the libc `strcmp` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `avr32`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Defines aliases so related public names share one implementation body.

## Risks
- Results must be based on unsigned-byte ordering, not signed char behavior or word-endian artifacts.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `91` lines in the listed source file.
- Build signal is successful assembly for the `avr32 target plus exported/hidden symbol resolution for strcmp`, `strcoll`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

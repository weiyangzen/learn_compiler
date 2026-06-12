# Research: sources/uclibc-ng/libc/string/arm/strcmp.S

## Purpose
This file provides the `arm assembly implementation for strcmp. In libc terms`, `strcmp` compares two NUL-terminated byte strings lexicographically; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `strcmp`, `strcoll`.
- Preprocessor/assembler helper macros referenced include `strong_alias`, `libc_hidden_def`.
- Included interfaces: `features.h`, `bits/arm_asm.h`, `bits/arm_bx.h`.
- Primary contract: `strcmp` compares two NUL-terminated byte strings lexicographically.

## Control Flow
- The loop loads from both strings, exits on mismatch or NUL, and returns the unsigned-byte difference/order. The assembly exposes labels such as `strcmp` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `features.h` include.
- `bits/arm_asm.h` include.
- `bits/arm_bx.h` include.
- preprocessor guard `defined(__thumb__) && !defined(__thumb2__)`.
- preprocessor guard `__UCLIBC_HAS_LOCALE__`.

## Integration Points
- Publishes or helps publish the libc `strcmp` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `arm`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Defines aliases so related public names share one implementation body.

## Risks
- Results must be based on unsigned-byte ordering, not signed char behavior or word-endian artifacts.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.
- Conditional ISA/ABI selection can produce correct code for one subtarget and broken code for another if guards drift.

## Test/Build Signals
- Source size signal: `75` lines in the listed source file.
- Build signal is successful assembly for the `arm target plus exported/hidden symbol resolution for strcmp`, `strcoll`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

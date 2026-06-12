# Research: sources/uclibc-ng/libc/string/avr32/bzero.S

## Purpose
This file provides the `avr32 assembly implementation for bzero. In libc terms`, `bzero` zero-fills a byte range and returns no value, usually implemented as a memset-compatible fast path with a zero fill value; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `bzero`.
- Preprocessor/assembler helper macros referenced include `HIDDEN_JUMPTARGET`.
- Included interfaces: `features.h`.
- Primary contract: `bzero` zero-fills a byte range and returns no value, usually implemented as a memset-compatible fast path with a zero fill value.

## Control Flow
- This is the zero-fill variant, so the data path is either a direct zeroing loop or a wrapper around the memset zero path. The assembly exposes labels such as `bzero` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `features.h` include.
- preprocessor guard `__UCLIBC_SUSV3_LEGACY__`.

## Integration Points
- Publishes or helps publish the libc `bzero` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `avr32`.

## Risks
- Zero/fill loops must preserve exact byte counts; explicit clearing must not be optimized away.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `24` lines in the listed source file.
- Build signal is successful assembly for the `avr32` target plus exported/hidden symbol resolution for `bzero`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

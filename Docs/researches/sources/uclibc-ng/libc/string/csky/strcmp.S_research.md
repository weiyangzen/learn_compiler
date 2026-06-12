# Research: sources/uclibc-ng/libc/string/csky/strcmp.S

## Purpose
This file provides the `csky assembly implementation for strcmp. In libc terms`, `strcmp` compares two NUL-terminated byte strings lexicographically; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops. This wrapper primarily chooses the C-SKY v1 or ABI v2 implementation by preprocessor include.

## Important APIs/Data Structures
- Included interfaces: `features.h`, `cskyv2/abiv2_strcmp.S`, `cskyv1/strcmp.S`.
- Primary contract: `strcmp` compares two NUL-terminated byte strings lexicographically.

## Control Flow
- Preprocessor control flow selects the architecture variant: ABI v2 builds include the `cskyv2` implementation, while other builds include the `cskyv1` implementation. The included file then owns the runtime loop structure.

## Dependencies
- `features.h` include.
- `cskyv2/abiv2_strcmp.S` include.
- `cskyv1/strcmp.S` include.
- preprocessor guard `__CSKYABIV2__`.

## Integration Points
- Publishes or helps publish the libc `strcmp` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `csky`.

## Risks
- Results must be based on unsigned-byte ordering, not signed char behavior or word-endian artifacts.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.
- Conditional ISA/ABI selection can produce correct code for one subtarget and broken code for another if guards drift.

## Test/Build Signals
- Source size signal: `14` lines in the listed source file.
- Build signal is successful assembly for the `csky` target plus exported/hidden symbol resolution for the local entry labels. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

# Research: sources/uclibc-ng/libc/string/avr32/bcopy.S

## Purpose
This file provides the `avr32 assembly implementation for bcopy. In libc terms`, `bcopy` copies bytes from source to destination using legacy BSD argument order and overlap-safe memmove semantics; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `bcopy`.
- Preprocessor/assembler helper macros referenced include `HIDDEN_JUMPTARGET`.
- Included interfaces: `features.h`.
- Primary contract: `bcopy` copies bytes from source to destination using legacy BSD argument order and overlap-safe memmove semantics.

## Control Flow
- This legacy interface has reversed source/destination arguments and must behave like memmove rather than memcpy when ranges overlap. The assembly exposes labels such as `bcopy` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `features.h` include.
- preprocessor guard `__UCLIBC_SUSV3_LEGACY__`.

## Integration Points
- Publishes or helps publish the libc `bcopy` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `avr32`.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `26` lines in the listed source file.
- Build signal is successful assembly for the `avr32` target plus exported/hidden symbol resolution for `bcopy`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

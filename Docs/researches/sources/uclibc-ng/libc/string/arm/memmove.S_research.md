# Research: sources/uclibc-ng/libc/string/arm/memmove.S

## Purpose
This file provides the `arm assembly implementation for memmove. In libc terms`, `memmove` copies a byte range while preserving behavior for overlapping source and destination ranges; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `memmove`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`.
- Included interfaces: `features.h`, `bits/arm_asm.h`.
- Primary contract: `memmove` copies a byte range while preserving behavior for overlapping source and destination ranges.

## Control Flow
- The branch point is the relative source/destination address: non-overlap or forward-safe cases copy low to high, while destructive overlap copies high to low. The assembly exposes labels such as `memmove` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `features.h` include.
- `bits/arm_asm.h` include.
- preprocessor guard `defined(__thumb__) && !defined(__thumb2__)`.

## Integration Points
- Publishes or helps publish the libc `memmove` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `arm`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.
- Conditional ISA/ABI selection can produce correct code for one subtarget and broken code for another if guards drift.

## Test/Build Signals
- Source size signal: `61` lines in the listed source file.
- Build signal is successful assembly for the `arm` target plus exported/hidden symbol resolution for `memmove`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

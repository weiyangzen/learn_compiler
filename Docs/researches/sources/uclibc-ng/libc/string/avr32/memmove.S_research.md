# Research: sources/uclibc-ng/libc/string/avr32/memmove.S

## Purpose
This file provides the `avr32 assembly implementation for memmove. In libc terms`, `memmove` copies a byte range while preserving behavior for overlapping source and destination ranges; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `memmove`.
- Local macros/constants: `dst`, `src`, `len`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`, `len`, `src`, `dst`, `HIDDEN_JUMPTARGET`.
- Primary contract: `memmove` copies a byte range while preserving behavior for overlapping source and destination ranges.

## Control Flow
- The branch point is the relative source/destination address: non-overlap or forward-safe cases copy low to high, while destructive overlap copies high to low. The assembly exposes labels such as `memmove`, `.Lmore_than_31`, `.Laligned_copy`, `.Lless_than_32`, `.Lless_than_16`, `.Lunaligned_src`, `.Lunaligned_dst` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- No external includes are present in this source; dependencies are the target assembler ABI and the parent build selecting this file.

## Integration Points
- Publishes or helps publish the libc `memmove` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `avr32`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `116` lines in the listed source file.
- Build signal is successful assembly for the `avr32` target plus exported/hidden symbol resolution for `memmove`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

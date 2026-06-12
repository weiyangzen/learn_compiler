# Research: sources/uclibc-ng/libc/string/avr32/memcpy.S

## Purpose
This file provides the `avr32 assembly implementation for memcpy. In libc terms`, `memcpy` copies a byte range where overlap is not supported by the C contract; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `memcpy`.
- Local macros/constants: `dst`, `src`, `len`.
- Preprocessor/assembler helper macros referenced include `src`, `libc_hidden_def`, `len`, `dst`.
- Primary contract: `memcpy` copies a byte range where overlap is not supported by the C contract.

## Control Flow
- The main control-flow concern is alignment setup, bulk word/block copying, and a short tail-copy path; callers must avoid overlap. The assembly exposes labels such as `memcpy`, `.Lmore_than_31`, `.Laligned_copy`, `.Lless_than_32`, `.Lless_than_16`, `.Lunaligned_src`, `.Lunaligned_dst` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- No external includes are present in this source; dependencies are the target assembler ABI and the parent build selecting this file.

## Integration Points
- Publishes or helps publish the libc `memcpy` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `avr32`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `111` lines in the listed source file.
- Build signal is successful assembly for the `avr32` target plus exported/hidden symbol resolution for `memcpy`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

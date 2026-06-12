# Research: sources/uclibc-ng/libc/string/frv/memcpy.S

## Purpose
This file provides the `frv assembly implementation for memcpy. In libc terms`, `memcpy` copies a byte range where overlap is not supported by the C contract; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `memcpy`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`.
- Included interfaces: `features.h`.
- Primary contract: `memcpy` copies a byte range where overlap is not supported by the C contract.

## Control Flow
- The main control-flow concern is alignment setup, bulk word/block copying, and a short tail-copy path; callers must avoid overlap. The assembly exposes labels such as `memcpy`, `memcpy_2`, `memcpy_4`, `memcpy_8`, `memcpy_16`, `memcpy_32` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `features.h` include.

## Integration Points
- Publishes or helps publish the libc `memcpy` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `frv`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `127` lines in the listed source file.
- Build signal is successful assembly for the `frv` target plus exported/hidden symbol resolution for `memcpy`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

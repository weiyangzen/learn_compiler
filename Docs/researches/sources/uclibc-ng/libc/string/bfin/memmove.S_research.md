# Research: sources/uclibc-ng/libc/string/bfin/memmove.S

## Purpose
This file provides the `bfin assembly implementation for memmove. In libc terms`, `memmove` copies a byte range while preserving behavior for overlapping source and destination ranges; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `_memmove`, `memmove`.
- Preprocessor/assembler helper macros referenced include `LSETUP`, `libc_hidden_def`, `ENTRY`.
- Included interfaces: `sysdep.h`.
- Primary contract: `memmove` copies a byte range while preserving behavior for overlapping source and destination ranges.

## Control Flow
- The branch point is the relative source/destination address: non-overlap or forward-safe cases copy low to high, while destructive overlap copies high to low. The assembly exposes labels such as `.Lno_overlap`, `.Lquad_loop`, `.Lquad_loop_s`, `.Lquad_loop_e`, `.Lbytes`, `.Lbyte2_s`, `.Lbyte2_e`, `.Lfinished`, `.Loverlap`, `.Lol_s`, plus 2 more and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `sysdep.h` include.
- preprocessor guard `!defined(__WORKAROUND_AVOID_DAG1)`.
- preprocessor guard `defined(__WORKAROUND_SPECULATIVE_LOADS)`.

## Integration Points
- Publishes or helps publish the libc `memmove` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `bfin`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `100` lines in the listed source file.
- Build signal is successful assembly for the `bfin target plus exported/hidden symbol resolution for _memmove`, `memmove`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

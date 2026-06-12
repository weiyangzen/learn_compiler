# Research: sources/uclibc-ng/libc/string/bfin/memcmp.S

## Purpose
This file provides the `bfin assembly implementation for memcmp. In libc terms`, `memcmp` compares two byte ranges and returns a signed ordering based on the first differing byte; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `_memcmp`, `memcmp`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`, `ENTRY`, `LSETUP`, `weak_alias`.
- Included interfaces: `sysdep.h`.
- Primary contract: `memcmp` compares two byte ranges and returns a signed ordering based on the first differing byte.

## Control Flow
- The flow advances over equal bytes or words until the first difference, then computes a signed byte ordering result. The assembly exposes labels such as `.Lquad_loop_s`, `.Lquad_loop_e`, `.Ltoo_small`, `.Lbytes`, `.Lbyte_loop_s`, `.Lbyte_loop_e`, `.Ldifferent`, `.Lquad_different`, `.Lfinished` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `sysdep.h` include.
- preprocessor guard `!defined(__WORKAROUND_AVOID_DAG1)`.
- preprocessor guard `__UCLIBC_SUSV3_LEGACY__`.

## Integration Points
- Publishes or helps publish the libc `memcmp` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `bfin`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Defines aliases so related public names share one implementation body.

## Risks
- Results must be based on unsigned-byte ordering, not signed char behavior or word-endian artifacts.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `104` lines in the listed source file.
- Build signal is successful assembly for the `bfin target plus exported/hidden symbol resolution for _memcmp`, `memcmp`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

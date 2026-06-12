# Research: sources/uclibc-ng/libc/string/csky/cskyv2/abiv2_memcpy.S

## Purpose
This file provides the `csky assembly implementation for memcpy. In libc terms`, `memcpy` copies a byte range where overlap is not supported by the C contract; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `Wmemcpy`.
- Local macros/constants: `Wmemcpy`.
- Preprocessor/assembler helper macros referenced include `libc_hidden_def`, `Wmemcpy`.
- Primary contract: `memcpy` copies a byte range where overlap is not supported by the C contract.

## Control Flow
- The main control-flow concern is alignment setup, bulk word/block copying, and a short tail-copy path; callers must avoid overlap. The assembly exposes labels such as `Wmemcpy`, `.L0`, `.L_aligned_and_len_larger_16bytes`, `.L_aligned_and_len_less_16bytes`, `.L_copy_by_byte`, `.L_return`, `.L_dest_not_aligned`, `.L1`, `.L_dest_aligned_but_src_not_aligned`, `.L_not_aligned_and_len_larger_16bytes`, plus 2 more and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- preprocessor guard `__cskyLE__`.
- preprocessor guard `WANT_WIDE`.

## Integration Points
- Publishes or helps publish the libc `memcpy` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `csky`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.
- Conditional ISA/ABI selection can produce correct code for one subtarget and broken code for another if guards drift.

## Test/Build Signals
- Source size signal: `191` lines in the listed source file.
- Build signal is successful assembly for the `csky` target plus exported/hidden symbol resolution for `Wmemcpy`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

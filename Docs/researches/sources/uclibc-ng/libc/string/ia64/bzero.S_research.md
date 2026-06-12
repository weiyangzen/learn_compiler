# Research: sources/uclibc-ng/libc/string/ia64/bzero.S

## Purpose
This file provides the `ia64 assembly implementation for bzero. In libc terms`, `bzero` zero-fills a byte range and returns no value, usually implemented as a memset-compatible fast path with a zero fill value; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `bzero`.
- Local macros/constants: `dest`, `cnt`, `tmp`, `save_lc`, `ptr0`, `ptr1`, `ptr2`, `ptr3`, `ptr9`, `loopcnt`, `linecnt`, `bytecnt`, `p_scr`, `p_unalgn`, `p_y`, `p_n`, plus 11 more.
- Preprocessor/assembler helper macros referenced include `myval`, `tmp`, `p_nn`, `MIN1P1HALF`, `ptr0`, `ENTRY`, `ptr2`, `p_scr`, `linecnt`, `p_yy`, `ptr9`, `loopcnt`, `ptr1`, `dest`, plus 15 more.
- Included interfaces: `sysdep.h`.
- Primary contract: `bzero` zero-fills a byte range and returns no value, usually implemented as a memset-compatible fast path with a zero fill value.

## Control Flow
- This is the zero-fill variant, so the data path is either a direct zeroing loop or a wrapper around the memset zero path. The assembly exposes labels such as `.l1b`, `.pref_l1b`, `.l1bx`, `.fraction_of_line`, `.l2`, `.store_words`, `.move_bytes_from_alignment`, `.restore_and_exit`, `.move_bytes_unaligned` and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `sysdep.h` include.
- preprocessor guard `__UCLIBC_SUSV3_LEGACY__`.
- preprocessor guard `defined(USE_INT)`.
- preprocessor guard `defined(USE_FLP)`.

## Integration Points
- Publishes or helps publish the libc `bzero` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `ia64`.

## Risks
- Zero/fill loops must preserve exact byte counts; explicit clearing must not be optimized away.
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `319` lines in the listed source file.
- Build signal is successful assembly for the `ia64` target plus exported/hidden symbol resolution for `bzero`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

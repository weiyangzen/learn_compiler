# Research: sources/uclibc-ng/libc/string/ia64/memccpy.S

## Purpose
This file provides the `ia64 assembly implementation for memccpy. In libc terms`, `memccpy` copies until a requested byte is seen or the byte count is exhausted, returning the byte after the copied sentinel on success; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `memccpy`.
- Local macros/constants: `OP_T_THRES`, `OPSIZ`, `saved_pr`, `saved_lc`, `dest`, `src`, `len`, `asrc`, `tmp`, `char`, `charx8`, `saved_ec`, `sh2`, `sh1`, `loopcnt`, `value`, plus 1 more.
- Preprocessor/assembler helper macros referenced include `OP_T_THRES`, `saved_ec`, `tmp`, `len`, `ENTRY`, `END`, `ALIGN`, `charx8`, `src`, `loopcnt`, `asrc`, `dest`, `saved_lc`, `sh2`, plus 5 more.
- Included interfaces: `sysdep.h`, `softpipe.h`.
- Primary contract: `memccpy` copies until a requested byte is seen or the byte count is exhausted, returning the byte after the copied sentinel on success.

## Control Flow
- The copy loop stores each byte and checks for the sentinel after copying, returning the post-sentinel destination pointer only when found. The assembly exposes labels such as `.l1`, `.dest_aligned`, `.l2`, `.src_aligned`, `.l3`, `.back2`, `.cpyfew`, `.l4`, `.foundit`, `.restore_and_exit`, plus 5 more and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- `sysdep.h` include.
- `softpipe.h` include.
- preprocessor guard `GAS_ALIGN_BREAKS_UNWIND_INFO`.

## Integration Points
- Publishes or helps publish the libc `memccpy` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `ia64`.

## Risks
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.

## Test/Build Signals
- Source size signal: `212` lines in the listed source file.
- Build signal is successful assembly for the `ia64` target plus exported/hidden symbol resolution for `memccpy`. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.

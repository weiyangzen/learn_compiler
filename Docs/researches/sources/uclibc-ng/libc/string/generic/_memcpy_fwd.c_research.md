# Research: sources/uclibc-ng/libc/string/generic/_memcpy_fwd.c

## Purpose
This file provides the C implementation for `memcpy in the generic string area. In libc terms`, `memcpy` copies a byte range where overlap is not supported by the C contract; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. As a generic source, it is also the semantic reference for architecture implementations that provide optimized replacements.

## Important APIs/Data Structures
- C functions defined: `_wordcopy_fwd_aligned`, `_wordcopy_fwd_dest_aligned`.
- Preprocessor/assembler helper macros referenced include `MERGE`, `OP_T_THRES`, `OPSIZ`.
- Primary contract: `memcpy` copies a byte range where overlap is not supported by the C contract.

## Control Flow
- The main control-flow concern is alignment setup, bulk word/block copying, and a short tail-copy path; callers must avoid overlap. The generic implementation adds alignment probes and word-at-a-time detection to avoid pure byte loops for larger inputs.

## Dependencies
- No external includes are present in this source; dependencies are the target assembler ABI and the parent build selecting this file.

## Integration Points
- Publishes or helps publish the libc `memcpy` entry point used by application code and by other libc routines.
- Acts as a portable fallback and behavior reference when an architecture directory does not override the function.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Word-at-a-time logic depends on pointer alignment and byte order; mistakes usually surface only on unaligned or endian-specific cases.

## Test/Build Signals
- Source size signal: `185` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

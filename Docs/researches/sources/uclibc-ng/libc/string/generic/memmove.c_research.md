# Research: sources/uclibc-ng/libc/string/generic/memmove.c

## Purpose
This file provides the C implementation for `memmove in the generic string area. In libc terms`, `memmove` copies a byte range while preserving behavior for overlapping source and destination ranges; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. As a generic source, it is also the semantic reference for architecture implementations that provide optimized replacements.

## Important APIs/Data Structures
- C functions defined: `_wordcopy_bwd_aligned`, `_wordcopy_bwd_dest_aligned`.
- Exported/visibility symbols and aliases: `memmove`.
- Preprocessor/assembler helper macros referenced include `OP_T_THRES`, `BYTE_COPY_FWD`, `BYTE_COPY_BWD`, `PAGE_COPY_FWD_MAYBE`, `WORD_COPY_BWD`, `WORD_COPY_FWD`, `OPSIZ`, `MERGE`, `libc_hidden_weak`.
- Included interfaces: `string.h`, `memcopy.h`, `pagecopy.h`, `_memcpy_fwd.c`.
- Primary contract: `memmove` copies a byte range while preserving behavior for overlapping source and destination ranges.

## Control Flow
- The branch point is the relative source/destination address: non-overlap or forward-safe cases copy low to high, while destructive overlap copies high to low. The generic implementation adds alignment probes and word-at-a-time detection to avoid pure byte loops for larger inputs.

## Dependencies
- `string.h` include.
- `memcopy.h` include.
- `pagecopy.h` include.
- `_memcpy_fwd.c` include.
- preprocessor guard `defined(__ARCH_HAS_BWD_MEMCPY__) || defined(__mips__)`.
- preprocessor guard `!defined(__ARCH_HAS_BWD_MEMCPY_) && !defined(__mips__)`.

## Integration Points
- Publishes or helps publish the libc `memmove` entry point used by application code and by other libc routines.
- Acts as a portable fallback and behavior reference when an architecture directory does not override the function.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Word-at-a-time logic depends on pointer alignment and byte order; mistakes usually surface only on unaligned or endian-specific cases.

## Test/Build Signals
- Source size signal: `292` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

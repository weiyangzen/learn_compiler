# Research: sources/uclibc-ng/libc/string/cris/memmove.c

## Purpose
This file provides the C implementation for `memmove in the cris string area. In libc terms`, `memmove` copies a byte range while preserving behavior for overlapping source and destination ranges; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `memmove`.
- Preprocessor/assembler helper macros referenced include `OP_T_THRES`, `BYTE_COPY_FWD`, `libc_hidden_def`, `BYTE_COPY_BWD`, `PAGE_COPY_FWD_MAYBE`, `WORD_COPY_BWD`, `WORD_COPY_FWD`, `OPSIZ`.
- Included interfaces: `string.h`, `memcopy.h`, `../generic/pagecopy.h`.
- Primary contract: `memmove` copies a byte range while preserving behavior for overlapping source and destination ranges.

## Control Flow
- The branch point is the relative source/destination address: non-overlap or forward-safe cases copy low to high, while destructive overlap copies high to low.

## Dependencies
- `string.h` include.
- `memcopy.h` include.
- `../generic/pagecopy.h` include.
- preprocessor guard `1`.

## Integration Points
- Publishes or helps publish the libc `memmove` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `cris`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Word-at-a-time logic depends on pointer alignment and byte order; mistakes usually surface only on unaligned or endian-specific cases.

## Test/Build Signals
- Source size signal: `99` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

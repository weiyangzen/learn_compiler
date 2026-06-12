# Research: sources/uclibc-ng/libc/string/generic/memcpy.c

## Purpose
This file provides the C implementation for `memcpy in the generic string area. In libc terms`, `memcpy` copies a byte range where overlap is not supported by the C contract; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. As a generic source, it is also the semantic reference for architecture implementations that provide optimized replacements.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `memcpy`.
- Preprocessor/assembler helper macros referenced include `OP_T_THRES`, `BYTE_COPY_FWD`, `PAGE_COPY_FWD_MAYBE`, `WORD_COPY_FWD`, `OPSIZ`, `libc_hidden_weak`.
- Included interfaces: `string.h`, `memcopy.h`, `pagecopy.h`, `_memcpy_fwd.c`.
- Primary contract: `memcpy` copies a byte range where overlap is not supported by the C contract.

## Control Flow
- The main control-flow concern is alignment setup, bulk word/block copying, and a short tail-copy path; callers must avoid overlap. The generic implementation adds alignment probes and word-at-a-time detection to avoid pure byte loops for larger inputs.

## Dependencies
- `string.h` include.
- `memcopy.h` include.
- `pagecopy.h` include.
- `_memcpy_fwd.c` include.

## Integration Points
- Publishes or helps publish the libc `memcpy` entry point used by application code and by other libc routines.
- Acts as a portable fallback and behavior reference when an architecture directory does not override the function.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.
- Word-at-a-time logic depends on pointer alignment and byte order; mistakes usually surface only on unaligned or endian-specific cases.

## Test/Build Signals
- Source size signal: `60` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

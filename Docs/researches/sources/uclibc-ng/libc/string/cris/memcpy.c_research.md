# Research: sources/uclibc-ng/libc/string/cris/memcpy.c

## Purpose
This file provides the C implementation for `memcpy in the cris string area. In libc terms`, `memcpy` copies a byte range where overlap is not supported by the C contract; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions.

## Important APIs/Data Structures
- C functions defined: `memcpy`.
- Exported/visibility symbols and aliases: `memcpy`.
- Local macros/constants: `MEMCPY_BY_BLOCK_THRESHOLD`.
- Preprocessor/assembler helper macros referenced include `MEMCPY_BY_BLOCK_THRESHOLD`, `libc_hidden_def`.
- Included interfaces: `string.h`.
- Primary contract: `memcpy` copies a byte range where overlap is not supported by the C contract.

## Control Flow
- The main control-flow concern is alignment setup, bulk word/block copying, and a short tail-copy path; callers must avoid overlap.

## Dependencies
- `string.h` include.
- preprocessor guard `__arch_v32`.
- preprocessor guard `__arch_common_v10_v32`.

## Integration Points
- Publishes or helps publish the libc `memcpy` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `cris`.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- Copy direction, overlap semantics, and off-by-one tail handling are the highest-risk behavior points.

## Test/Build Signals
- Source size signal: `242` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

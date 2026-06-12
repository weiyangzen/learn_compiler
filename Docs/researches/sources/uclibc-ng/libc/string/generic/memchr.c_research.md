# Research: sources/uclibc-ng/libc/string/generic/memchr.c

## Purpose
This file provides the C implementation for `memchr in the generic string area. In libc terms`, `memchr` scans a bounded memory range for the first matching byte and returns a pointer or null; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. As a generic source, it is also the semantic reference for architecture implementations that provide optimized replacements.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `memchr`.
- Local macros/constants: `LONG_MAX_32_BITS`.
- Preprocessor/assembler helper macros referenced include `LONG_MAX_32_BITS`, `libc_hidden_weak`.
- Included interfaces: `string.h`, `stdlib.h`, `limits.h`, `memcopy.h`.
- Primary contract: `memchr` scans a bounded memory range for the first matching byte and returns a pointer or null.

## Control Flow
- The scan normalizes the target byte, probes byte/word chunks, and exits on the first match or length exhaustion. The generic implementation adds alignment probes and word-at-a-time detection to avoid pure byte loops for larger inputs.

## Dependencies
- `string.h` include.
- `stdlib.h` include.
- `limits.h` include.
- `memcopy.h` include.
- preprocessor guard `LONG_MAX <= LONG_MAX_32_BITS`.
- preprocessor guard `LONG_MAX > LONG_MAX_32_BITS`.
- preprocessor guard `LONG_MAX > 2147483647`.

## Integration Points
- Publishes or helps publish the libc `memchr` entry point used by application code and by other libc routines.
- Acts as a portable fallback and behavior reference when an architecture directory does not override the function.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.

## Risks
- The primary risk is divergence from the standard libc contract while preserving the symbol name and ABI.

## Test/Build Signals
- Source size signal: `174` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

# Research: sources/uclibc-ng/libc/string/generic/rawmemchr.c

## Purpose
This file provides the C implementation for `rawmemchr in the generic string area. In libc terms`, `rawmemchr` scans forward for a byte with the caller responsible for guaranteeing that the byte exists; the source implements that contract while fitting uClibc-ng symbol visibility and configuration conventions. As a generic source, it is also the semantic reference for architecture implementations that provide optimized replacements.

## Important APIs/Data Structures
- Exported/visibility symbols and aliases: `rawmemchr`.
- Local macros/constants: `LONG_MAX_32_BITS`.
- Preprocessor/assembler helper macros referenced include `LONG_MAX_32_BITS`, `libc_hidden_def`.
- Included interfaces: `string.h`, `stdlib.h`, `limits.h`, `memcopy.h`.
- Primary contract: `rawmemchr` scans forward for a byte with the caller responsible for guaranteeing that the byte exists.

## Control Flow
- The unbounded scan assumes a match exists, so it can omit the length-exhaustion branch present in memchr. The generic implementation adds alignment probes and word-at-a-time detection to avoid pure byte loops for larger inputs.

## Dependencies
- `string.h` include.
- `stdlib.h` include.
- `limits.h` include.
- `memcopy.h` include.
- preprocessor guard `__USE_GNU`.
- preprocessor guard `LONG_MAX <= LONG_MAX_32_BITS`.
- preprocessor guard `LONG_MAX > LONG_MAX_32_BITS`.
- preprocessor guard `LONG_MAX > 2147483647`.

## Integration Points
- Publishes or helps publish the libc `rawmemchr` entry point used by application code and by other libc routines.
- Acts as a portable fallback and behavior reference when an architecture directory does not override the function.
- Uses uClibc-ng hidden symbol macros so internal libc calls can bind without public PLT overhead.
- Availability is controlled by feature-test macros, so the public symbol only appears for the requested standards namespace.

## Risks
- The primary risk is divergence from the standard libc contract while preserving the symbol name and ABI.

## Test/Build Signals
- Source size signal: `161` lines in the listed source file.
- Build signal is successful C compilation into the uClibc-ng string archive with expected hidden aliases. Runtime confidence comes from libc string tests for boundary lengths, empty strings, aliasing, and architecture-specific alignment behavior.

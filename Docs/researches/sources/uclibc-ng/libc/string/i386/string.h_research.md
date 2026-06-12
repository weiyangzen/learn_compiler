# Research: sources/uclibc-ng/libc/string/i386/string.h

## Purpose
This header customizes shared memory/string implementation machinery for the `i386` backend. It defines macros, thresholds, or helper declarations used by C sources in the listed set so that generic algorithms can run with architecture-specific word-copy or page-copy behavior.

## Important APIs/Data Structures
- C functions defined: `inlined_strlen`.
- Local macros/constants: `_LIBC_STRING_i386_H`, `small_store`, `memset`, `small_move`, `mempcpy`, `memcpy`, `strlen`, `stpcpy`, `strcpy`, `memchr`.
- Preprocessor/assembler helper macros referenced include `small_store`, `strlen`, `small_move`, `memcpy`, `memchr`, `strcpy`, `mempcpy`, `stpcpy`, `memset`, `_LIBC_STRING_i386_H`.
- Primary contract: `memchr` scans a bounded memory range for the first matching byte and returns a pointer or null.

## Control Flow
- There is no direct runtime entry point in this header. Control flow is injected into includers through macros that align pointers, dispatch to word-copy helpers, merge shifted words for unaligned accesses, or disable generic page-copy behavior for the target.

## Dependencies
- preprocessor guard `!defined _STRING_H`.
- preprocessor guard `_LIBC_STRING_i386_H`.
- preprocessor guard `1`.
- preprocessor guard `0`.
- preprocessor guard `defined __OPTIMIZE__`.

## Integration Points
- Publishes or helps publish the libc `memchr` entry point used by application code and by other libc routines.
- Overrides or augments the generic implementation when uClibc-ng is configured for `i386`.
- Integrated by inclusion into listed C sources rather than by producing an object file directly.

## Risks
- Inline x86 assembly constraints can be miscompiled if compiler assumptions, clobbers, or inlining expectations change.

## Test/Build Signals
- Source size signal: `338` lines in the listed source file.
- Build signal is successful inclusion by the paired C implementations with macro expansion for all alignment and byte-order cases; runtime confidence comes from the memory/string callers that exercise these macros.

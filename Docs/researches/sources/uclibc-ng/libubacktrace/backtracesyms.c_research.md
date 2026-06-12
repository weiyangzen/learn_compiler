# Research: sources/uclibc-ng/libubacktrace/backtracesyms.c

## Purpose
Implements `backtrace_symbols()`, converting an array of return addresses into malloc-owned printable strings using dynamic linker symbol lookup.

## Important APIs/Data Structures
- Public API: `char **backtrace_symbols(void *const *array, int size)`.
- Uses VLA arrays `Dl_info info[size]` and `int status[size]` for per-address lookup results.
- `WORD_WIDTH` is selected from `__ELF_NATIVE_CLASS` for address formatting estimates.

## Control Flow
The first pass calls `dladdr()` for each address and accumulates the total bytes needed for all strings. It allocates one block containing the pointer table followed by string storage, then formats each entry as `file(symbol+offset) [addr]` when possible or `[addr]` otherwise.

## Dependencies
Depends on `<execinfo.h>`, `<dlfcn.h>`, `<link.h>`, stdio/string/stdlib/assert, and `dladdr()` support from libdl.

## Integration Points
Typically consumes frames returned by `backtrace()`. Callers own the returned pointer and free it once; individual strings point inside the same allocation.

## Risks
Uses GNU pointer arithmetic on `void *` for symbol offsets. VLAs scale with `size` and can consume stack for large frame arrays. Length estimation must remain conservative or formatted output could overflow; an assert checks the final pointer only in assert-enabled builds.

## Test/Build Signals
Tests should verify formatting for known symbols, unknown addresses, zero-size input, 32-bit and 64-bit ELF classes, and that a single `free(result)` is sufficient.

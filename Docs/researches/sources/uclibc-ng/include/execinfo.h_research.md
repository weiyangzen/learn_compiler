# Research: sources/uclibc-ng/include/execinfo.h

## Purpose
`execinfo.h` declares GNU-compatible stack backtrace helpers. It provides the public API used by diagnostics and crash-reporting code to capture return addresses and render them as symbols.

## Important APIs/data structures
The APIs are `backtrace(void **array`, `int size)`, `backtrace_symbols(void *const *array`, `int size)`, `and backtrace_symbols_fd(void *const *array`, `int size`, `int fd). backtrace_symbols returns a newly allocated string vector`, `while backtrace_symbols_fd` writes symbol information directly to a file descriptor.

## Control flow
Callers first allocate an address array and pass it to `backtrace`, which returns the number of frames stored. That array can then be passed to `backtrace_symbols` for heap-allocated textual names or to `backtrace_symbols_fd` for direct output.

## Dependencies
The header depends on `<features.h>` and cdefs attributes such as `__THROW` and `__nonnull`. Implementations typically depend on unwind metadata, dynamic loader symbol lookup, malloc, and file descriptor I/O.

## Integration points
Diagnostic libraries, assertion handlers, logging code, and tests that inspect call stacks include this header. It integrates with symbol tables and unwind behavior determined by compiler flags and linker output.

## Risks
Backtraces can be incomplete when frame pointers or unwind tables are unavailable. `backtrace_symbols` requires heap allocation, so it is not ideal for low-memory or async-signal contexts. The API is GNU-compatible but not ISO C or POSIX.

## Test/build signals
Build tests should confirm the prototypes are visible and C++ compatible. Runtime tests should call nested functions, capture a small stack, confirm a positive frame count, free the `backtrace_symbols` result, and verify `backtrace_symbols_fd` writes without allocation-related crashes.

# Research: sources/newlib-cygwin/newlib/libc/include/memory.h

## Purpose
This compatibility header maps traditional `<memory.h>` usage onto `<string.h>`.

## Important APIs/data structures
It defines `_MEMORY_H` and pulls in the memory function declarations from `<string.h>`, such as `memcpy`, `memmove`, `memcmp`, `memchr`, and `memset`.

## Control flow
The header has a simple include guard and includes `<string.h>`.

## Dependencies
It depends directly on `<string.h>`.

## Integration points
Legacy code can include `<memory.h>` and receive the same memory API declarations as `<string.h>`.

## Risks
Any issue in `<string.h>` propagates here. The wrapper should remain thin to avoid divergent declarations between memory and string headers.

## Test/build signals
Compile tests should confirm code including only `<memory.h>` can call standard memory functions without duplicate declaration warnings.

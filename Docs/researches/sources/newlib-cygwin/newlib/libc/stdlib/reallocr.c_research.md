# Research: sources/newlib-cygwin/newlib/libc/stdlib/reallocr.c

## Purpose
Selects the reentrant `realloc` implementation from Newlib's shared malloc source.

## Important APIs/Data Structures
Defines `DEFINE_REALLOC` and includes `_mallocr.c`, generating `_realloc_r` for the standard allocator build.

## Control Flow
No standalone logic exists in this file. Preprocessor selection controls which `_mallocr.c` code is emitted.

## Dependencies
Depends on `_mallocr.c`, allocator chunk metadata, free lists, locks, and system memory hooks.

## Integration Points
`realloc.c` public wrapper calls the symbol generated through this file unless an alternate allocator is configured.

## Risks
Because implementation is macro-included, local line count is misleading. Build order and macro definitions must avoid multiple definitions across allocator split files.

## Test/Build Signals
Link tests should confirm one `_realloc_r` definition. Runtime allocator tests should cover null pointer, shrink, grow, zero size, and failure preservation.

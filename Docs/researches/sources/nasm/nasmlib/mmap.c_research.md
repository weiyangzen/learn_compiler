# Research: sources/nasm/nasmlib/mmap.c

## Purpose
Provides optional file memory mapping for faster input access, with no-op fallbacks when `mmap` or `fileno` is unavailable.

## Important APIs/Data Structures
Exports `nasm_map_file(FILE *fp, off_t start, off_t len)` and `nasm_unmap_file(const void *p, size_t len)`. Internal state caches `nasm_pagemask`.

## Control Flow
When supported, page size is discovered and converted to a mask, requested offsets are aligned down, lengths rounded up, and `mmap` maps a read-only shared range. Unmap reverses the alignment before `munmap`. Unsupported builds return NULL and ignore unmap.

## Dependencies
Depends on configure macros, `nasmlib.h`, `mmap`, `sysconf`/`getpagesize`/`PAGE_SIZE`, `fileno`, and `is_power2`.

## Integration Points
Used by NASM file-reading paths that can prefer mapped buffers but must gracefully fall back to normal I/O.

## Risks
Mapping fails for zero length, huge lengths not representable as `size_t`, unknown page size, or unsupported platforms. Callers must pass the original requested length to unmap.

## Test/Build Signals
Tests should map a non-page-aligned slice and verify contents, then run on a no-mmap configuration to ensure NULL fallback is handled.

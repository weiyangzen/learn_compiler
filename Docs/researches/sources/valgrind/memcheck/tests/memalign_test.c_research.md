# Research: sources/valgrind/memcheck/tests/memalign_test.c

## Purpose
Validates `valloc` page alignment and checks double-free detection.

## Important APIs/data structures
Uses `sysconf(_SC_PAGE_SIZE)`, `valloc`, `free`, and assertions over pointer modulo page size.

## Control flow
The program records the page size, allocates ten page-aligned blocks of increasing sizes, asserts each pointer is page aligned, frees all ten, then frees the last one again.

## Dependencies
Depends on supported page sizes and `valloc` availability.

## Integration points
Tests Memcheck's aligned allocator replacement and double-free reporting.

## Risks
The page-size assertion recognizes common powers of two only. The final double free is intentional.

## Test/build signals
Assertions validate alignment. Memcheck should report the second `free(a[9])`.

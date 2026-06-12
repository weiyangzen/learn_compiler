# Research: sources/valgrind/memcheck/tests/malloc1.c

## Purpose
Exercises basic heap invalid access reporting around `malloc` and `free`.

## Important APIs/data structures
Uses `malloc`, `free`, a small `char` buffer, and function `really` to put errors in a non-main stack frame.

## Control flow
`really` allocates ten bytes, writes them validly, frees the buffer, writes after free, allocates again, performs one valid write, and writes one byte before the block.

## Dependencies
Depends only on standard C allocation APIs.

## Integration points
Connects Memcheck heap-state tracking to use-after-free and underrun reports.

## Risks
The second allocation is not freed, so leak output may coexist with access diagnostics depending on test options.

## Test/build signals
Memcheck should report a write after free and a write just before an allocated block.

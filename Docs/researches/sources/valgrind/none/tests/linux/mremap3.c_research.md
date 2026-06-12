# Research: sources/valgrind/none/tests/linux/mremap3.c

## Purpose
This test checks that a small mapping can be expanded with `mremap()` into adjacent free space at the same address. It also verifies that contents survive the expansion.

## Important APIs/data structures
The file uses `mmap()`, `munmap()`, `mremap()`, `strcpy()`, and `printf()`/`perror()`. The important pointer variables are `initial_area`, `area`, and `a2`.

## Control flow
`main()` first maps 40 KB near `0x10000000`, prints the actual address, and unmaps it. It remaps 4 KB at the same address, writes `Hello World`, then calls `mremap(area, 4096, 40960, 0)` to expand in place. It prints failures if the address changes and finally prints the preserved string.

## Dependencies
The test requires GNU/Linux `mremap()` and anonymous private mappings. It assumes the kernel can allocate or reuse the initial area so that the 4 KB mapping has adjacent free room for a 40 KB in-place expansion.

## Integration points
The Valgrind integration point is address-space metadata maintenance when a mapping grows in place. It also touches shadow/content preservation because the test reads the string after remapping.

## Risks
The requested initial address is a hint, not a guarantee. The program handles `mmap()` errors with `perror()` but continues through some failed conditions, so harness output matters.

## Test/build signals
Build needs `_GNU_SOURCE` and Linux mapping APIs. Runtime success prints matching addresses for the initial, small, and increased areas and then prints `Hello World`.

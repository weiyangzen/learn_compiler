# Research: sources/valgrind/memcheck/tests/wcsncpy.c

## Purpose

`wcsncpy.c` is a focused wide-character copy correctness test adapted from glibc's string tests. It checks `wcsncpy()` return value, copied contents, and zero-padding behavior across alignments, lengths, and character ranges.

## Important APIs/Data Structures

Global state includes `page_size`, `buf1`, and `buf2`. `impl_t` abstracts the `wcsncpy()` implementation. `do_one_test()` validates one copy, while `do_test()` constructs aligned source/destination pointers and input data.

## Control Flow

`main()` runs an initial large padded copy, discovers page size, and then loops through alignment and size combinations. `do_test()` bounds checks against the page size, fills source data, and delegates to `do_one_test()`. `do_one_test()` confirms the function returns `dst`, copied prefixes match, and extra destination slots are zeroed.

## Dependencies

The file depends on libc `wcsncpy()`, `wmemset()`, `calloc()`, `memcmp()`, `sysconf()`, and wide-character limits such as `WCHAR_MAX`.

## Integration Points

It is a Memcheck regression for optimized wide-copy functions and boundary/alignment-sensitive memory accesses. It does not use Valgrind client requests directly.

## Risks

The buffers and page-size checks approximate glibc test behavior but are simplified. It prints errors rather than failing via exit status in helper functions. Character generation assumes `max_char > 32`.

## Test/Build Signals

Success is silent completion with no printed `Wrong result` messages and no Memcheck errors. Build success requires wide-character APIs and `_SC_PAGE_SIZE`.

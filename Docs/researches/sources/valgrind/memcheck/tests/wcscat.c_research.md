# Research: sources/valgrind/memcheck/tests/wcscat.c

## Purpose

`wcscat.c` is a regression test for `wcscat()` on heap-allocated wide strings, tied to a KDE bug reference. It verifies concatenation and printing of a path-like wide string under Memcheck.

## Important APIs/Data Structures

The program uses `malloc()`, `wcsdup()`, `wcscat()`, `setlocale()`, `printf("%ls")`, and `free()`. It builds `str` by concatenating `add1` and `add2`.

## Control Flow

`main()` allocates enough storage for the final string, duplicates two source wide strings, initializes the destination as empty, appends both sources, sets locale to `en_US.utf8`, prints the result, and frees all allocations.

## Dependencies

It depends on libc wide-character/string APIs, locale support for `en_US.utf8`, and heap allocation. Memcheck must understand `wcscat()` memory accesses.

## Integration Points

The test is a standalone Memcheck regression for wide concatenation and wide output. It likely pairs with expected stdout/stderr files outside this source subset.

## Risks

The allocation uses `sizeof(L"...")`, which already accounts for wide-character bytes and the terminator for the literal. Locale availability can affect printing behavior on minimal systems. If `wcsdup()` is unavailable, portability suffers.

## Test/Build Signals

Successful runtime prints `/usr/lib/python310.zip:/usr/lib/python3.10:` and exits cleanly. Memcheck should not report invalid reads/writes during concatenation.

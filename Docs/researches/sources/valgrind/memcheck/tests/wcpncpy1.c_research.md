# Research: sources/valgrind/memcheck/tests/wcpncpy1.c

## Purpose

`wcpncpy1.c` tests Memcheck handling of `wcpncpy()` for initialized reads, padding, invalid writes, and overlapping wide-character copies.

## Important APIs/Data Structures

The program uses `wcpncpy()`, `wmemcmp()`, `malloc()`, `free()`, and `assert()`. It allocates a deliberately undersized `dest1` and a larger `dest2`, and uses a fixed wide string `in`.

## Control Flow

`main()` first calls `wcpncpy(dest1, dest2, 3)` to trigger an uninitialized read. It then checks normal short and padded copies with assertions. Later calls intentionally overflow `dest1` and perform overlapping source/destination copies in both directions within `dest2`.

## Dependencies

It depends on libc wide-character APIs, allocation, and assertions. The intended diagnostics depend on Memcheck intercepting wide string functions and tracking addressability/definedness.

## Integration Points

This is a standalone Memcheck regression test for wide-character copy semantics. Expected stderr files outside the listed source set normally encode the invalid-read/write and overlap diagnostics.

## Risks

The allocation `5*sizeof(wchar_t) + 2` is intentionally odd and architecture-sensitive in byte size. Wide-character function behavior can differ across libc implementations for overlap cases, which are undefined by C.

## Test/Build Signals

Build success requires `wcpncpy()` availability. Runtime signals are assertion success for valid cases and expected Memcheck reports for uninitialized read, invalid write, and overlap cases.

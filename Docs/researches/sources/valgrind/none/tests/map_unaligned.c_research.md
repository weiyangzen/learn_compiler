# Research: sources/valgrind/none/tests/map_unaligned.c

## Purpose
This file tests mapping and unmapping behavior around an unaligned fixed address. Its comment says unaligned `MAP_FIXED` mmap should fail on Linux and Darwin-style systems, making this a boundary case for mmap wrappers.

## Important APIs/data structures
The test uses `mmap()` and `munmap()` through `tests/sys_mman.h`, plus `perror()` and `exit()`. Pointers `p1` and `p2` record the aligned and unaligned mapping attempts.

## Control flow
`main()` maps one aligned 4096-byte anonymous read-only page, unmaps it, then tries to map 4096 bytes at `p1 + 1` with `MAP_FIXED`. If that unaligned fixed mapping returns `MAP_FAILED`, it prints `unaligned mmap failed` and exits 1. If it succeeds, it unmaps `p2` and exits 0.

## Dependencies
The file depends on the local mapping wrapper and OS `mmap()` semantics. The source comment documents platform differences, but the code expects the unaligned fixed mmap to succeed from the test's perspective.

## Integration points
This integrates with Valgrind's mmap client request handling for unaligned addresses and fixed mappings. It is likely intended to verify that Valgrind's wrapper mirrors a specific expected behavior or filters expected failure output.

## Risks
There is an apparent tension between the comment saying the call fails and the code treating `MAP_FAILED` as test failure. That makes harness expectations important when interpreting the result.

## Test/build signals
Build requires `tests/sys_mman.h`. Runtime success, as written, requires both mappings and unmaps to complete without hitting the `perror()` exits.

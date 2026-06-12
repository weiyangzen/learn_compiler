# Research: sources/valgrind/include/pub_tool_transtab.h

## Purpose

`pub_tool_transtab.h` exposes a public hook for safely discarding translated code over an address range.

## Important APIs and Data Structures

The single API is `VG_(discard_translations_safely)(Addr start, SizeT len, const HChar* who)`. It requests invalidation of translations covering the given address interval and records a textual reason or caller label through `who`.

## Control Flow

A tool or core-adjacent caller invokes the function after code bytes or mapping state change in a way that could make existing translations stale. The translation table handles safe discard rather than the caller manipulating cached translations directly.

## Dependencies

It includes `pub_tool_basics.h` for `VG_`, `Addr`, `SizeT`, and `HChar`. It depends on the core translation table/cache implementation.

## Integration Points

This integrates with self-modifying code handling, mapping invalidation, redirection changes, and tools that maintain per-translation metadata through `VG_(needs_superblock_discards)`.

## Risks

Incorrect ranges can leave stale translations active or discard too much translated code. The `who` string should be meaningful for diagnostics. Callers must use the safe API instead of assuming translation table internals.

## Test and Build Signals

Signals include self-modifying-code tests, mmap/munmap translation invalidation, discard callback delivery to tools with superblock metadata, and stress tests where discards occur while client threads execute.

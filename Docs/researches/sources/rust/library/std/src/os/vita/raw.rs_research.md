# Research: sources/rust/library/std/src/os/vita/raw.rs

## Purpose
This deprecated module defines Vita raw ABI type aliases retained for compatibility.

## Important APIs/Data Structures
It aliases `pthread_t`, `blkcnt_t`, `blksize_t`, `dev_t`, `ino_t`, `mode_t`, `nlink_t`, `off_t`, and `time_t` to the corresponding `libc` types.

## Control Flow
There is no runtime flow. All behavior is compile-time type aliasing.

## Dependencies
The file depends directly on the target `libc` crate definitions and on std stability/deprecation attributes.

## Integration Points
It supports raw type references from Vita platform modules and any compatibility path that still expects `std::os` raw aliases.

## Risks
The whole module is deprecated because std does not guarantee these aliases as the best source of ABI truth. Users should prefer `libc`, and changes in Vita libc can affect these aliases.

## Test/Build Signals
Successful Vita target compilation checks that libc exports the aliases. There is no meaningful runtime behavior to test.

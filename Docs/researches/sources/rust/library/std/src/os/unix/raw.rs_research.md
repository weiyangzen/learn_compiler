# Research: sources/rust/library/std/src/os/unix/raw.rs

## Purpose
This deprecated module preserves legacy Unix raw type aliases for source compatibility with older `std::os::unix::raw` users.

## Important APIs/Data Structures
It defines `uid_t = u32`, `gid_t = u32`, and `pid_t = i32`, then re-exports `pthread_t`, `blkcnt_t`, `time_t`, `blksize_t`, `dev_t`, `ino_t`, `mode_t`, `nlink_t`, and `off_t` from the active Unix platform raw module.

## Control Flow
There is no runtime control flow. Compile-time module resolution chooses `super::platform::raw` for target-specific aliases, and this module re-exports them under stable/deprecated names.

## Dependencies
It depends on the Unix platform module layout and on each target's `platform::raw` definitions. The whole module is marked deprecated in favor of the `libc` crate.

## Integration Points
`std::os::unix::raw` remains available to downstream code and to other std modules such as Unix thread extensions that need `pthread_t`.

## Risks
Hard-coded `uid_t` and `gid_t` aliases can be wrong for unusual Unix targets; this is why the module is deprecated. New code should avoid treating these aliases as authoritative ABI definitions.

## Test/Build Signals
Build signal is primarily successful compilation for every Unix target. API compatibility is checked by stability attributes and by downstream/test code still importing deprecated aliases.

# Research: sources/rust/library/std/src/os/unix/io/mod.rs

## Purpose
Documents and re-exports Unix file descriptor ownership APIs and defines unstable stdio descriptor swapping.

## Important APIs/Data Structures
The module re-exports `crate::os::fd::*`, including `RawFd`, `BorrowedFd`, `OwnedFd`, and fd conversion traits. The unstable sealed `StdioExt` trait provides `set_fd`, `replace_fd`, and `take_fd` for `Stdin`, `Stdout`, `Stderr`, and their locks.

## Control Flow
`StdioExt` on unlocked stdio delegates to locked handles. Writer locks flush before replacing descriptors. `take_fd` opens `/dev/null`, clones the existing fd, replaces stdio with null, and returns the clone. `replace_stdio_fd` uses WASI `fd_renumber`, Unix `dup2`, or returns unsupported on excluded targets.

## Dependencies
Depends on `crate::io` stdio types, `crate::os::fd`, `crate::sys::cvt`, libc fd operations, and `/dev/null` via `crate::fs::OpenOptions`.

## Integration Points
This is the public `std::os::unix::io` module and descriptor API compatibility point. `StdioExt` integrates stdio handles with `OwnedFd`-based ownership and low-level fd replacement.

## Risks
Stdio replacement can surprise C stdio or libraries that cloned descriptors. `dup2` does not set close-on-exec. Unsupported target cfgs must stay in sync with actual fd replacement capability. `/proc/self/mem` documentation highlights that fd APIs can interact with external memory-mutation mechanisms outside Rust safety.

## Test/Build Signals
Sibling tests cover fd debug formatting. Feature gate `stdio_swap` controls descriptor replacement. Platform build coverage validates cfg-selected implementation paths.

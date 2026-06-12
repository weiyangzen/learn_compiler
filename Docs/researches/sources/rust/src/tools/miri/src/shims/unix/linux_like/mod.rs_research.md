# Research: sources/rust/src/tools/miri/src/shims/unix/linux_like/mod.rs

## Purpose
This module file declares shim modules shared by Linux-like Unix targets.

## Important APIs and Data Structures
It exposes `epoll`, `eventfd`, `sync`, and `syscall` as public modules. It defines no functions or data structures itself.

## Control Flow
There is no runtime control flow. The module declarations make Linux-like eventing, futex synchronization, and syscall dispatch available to Linux and other Linux-like target shims.

## Dependencies
The file depends on sibling files or directories for `epoll`, `eventfd`, `sync`, and `syscall`.

## Integration Points
`linux/foreign_items.rs` imports `eventfd` and `syscall`, and dispatches epoll symbols into `epoll`. Raw Linux futex syscalls use `linux_like/sync.rs` through the syscall module.

## Risks
The risk is structural. Removing a declaration or renaming a sibling module breaks imports from Linux-specific dispatch code and other Unix shims.

## Test and Build Signals
Linux-target builds and tests for epoll, eventfd, and futex syscalls provide coverage. Missing modules fail at compile time.

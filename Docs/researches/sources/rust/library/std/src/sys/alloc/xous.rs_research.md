# Research: sources/rust/library/std/src/sys/alloc/xous.rs

## Purpose
Implements `System` allocation for Xous using a global `dlmalloc` protected by a yielding spin lock.

## Important APIs/Data Structures
Defines a global `DLMALLOC` with special test linkage, `GlobalAlloc for System`, and a `lock` module using `AtomicI32` plus a `DropLock` guard.

## Control Flow
Each allocation operation acquires the lock, calls dlmalloc, and releases on guard drop. Contention loops on `LOCKED.swap(1, Acquire)` and calls `crate::os::xous::ffi::do_yield()` while waiting.

## Dependencies
Depends on `dlmalloc`, atomics, Xous `do_yield`, and Rust allocation traits.

## Integration Points
Selected by `sys/alloc/mod.rs` for `target_os = "xous"`. Test linkage ensures one allocator instance between std and unit tests.

## Risks
Allocator safety depends on the lock fully serializing access to static mutable dlmalloc. Contention behavior depends on Xous yielding semantics. Symbol naming is an internal integration point.

## Test/Build Signals
Build signal is Xous cfg and exported internal symbol. Runtime tests should cover allocation under contention and lock release on panic-free paths.

# Research: sources/rust/library/std/src/sys/alloc/motor.rs

## Purpose
Implements `System` allocation for Motor OS by delegating to `moto_rt::alloc`.

## Important APIs/Data Structures
Implements `GlobalAlloc for System` with `alloc`, `alloc_zeroed`, `dealloc`, and `realloc`, all taking Rust `Layout` values directly except `realloc`, which also receives `new_size`.

## Control Flow
Each `GlobalAlloc` method forwards to the matching `moto_rt::alloc` function. Unsafe calls are limited to the operations whose trait preconditions match runtime allocator preconditions.

## Dependencies
Depends on `crate::alloc::{GlobalAlloc, Layout, System}` and `moto_rt::alloc`.

## Integration Points
Selected by `sys/alloc/mod.rs` for `target_os = "motor"`. It is part of Motor's broader `std::sys` integration with args, env, fd, and exit shims.

## Risks
The backend assumes `moto_rt` uses Rust-compatible layout semantics and alignment. Error signaling is pointer-null based through the allocator API.

## Test/Build Signals
Build signal is Motor target cfg. Runtime tests should cover nonzero allocation, zeroed allocation contents, deallocation, and realloc growth/shrink behavior.

# Research: sources/rust/library/std/src/sys/alloc/hermit.rs

## Purpose
Implements `System` allocation for Hermit by forwarding allocation operations to `hermit_abi`.

## Important APIs/Data Structures
Implements `GlobalAlloc for System` with `alloc`, `dealloc`, and `realloc`. Each method extracts size and alignment from `Layout` and calls `hermit_abi::malloc`, `free`, or `realloc`.

## Control Flow
Allocation is a direct syscall/runtime delegation. `alloc` returns the Hermit allocation pointer. `dealloc` passes the original pointer, size, and alignment. `realloc` passes old size/alignment plus the requested new size.

## Dependencies
Depends on `crate::alloc::{GlobalAlloc, Layout, System}` and the Hermit ABI allocation functions.

## Integration Points
Selected by `sys/alloc/mod.rs` for `target_os = "hermit"`. It provides the `std::alloc::System` backend on Hermit targets.

## Risks
Correctness depends on Hermit ABI honoring Rust layout size/alignment. The backend does not add fallback alignment logic, so ABI behavior is part of the contract.

## Test/Build Signals
Build signal is target cfg inclusion. Tests would need Hermit runtime allocation smoke tests for allocate, deallocate, and resize.

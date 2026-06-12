# Research: sources/rust/tests/ui/allocator/auxiliary/custom.rs

## Purpose
This UI test fixture exercises allocator integration, `#[global_allocator]`, allocation error handling, and allocator ABI diagnostics in `custom.rs`. It preserves a focused regression or parser/type-checker behavior under compiletest.

## Important APIs/Data Structures
Declared items include `alloc`, `dealloc`, `A`. Important impl targets include `GlobalAlloc for A`. Allocator-facing APIs include `GlobalAlloc`, `Allocator`, `Layout`, `System`, `Global`, `#[global_allocator]`, and allocation/deallocation hooks where they appear.

## Control Flow
The fixture defines helper functions (`alloc`, `dealloc`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `#![feature(allocator_api)]`
- `#![crate_type = "rlib"]`
- `use std::alloc::{GlobalAlloc, System, Layout}`
- `use std::sync::atomic::{AtomicUsize, Ordering}`

## Integration Points
As an auxiliary crate, it is built to support sibling UI tests rather than to provide standalone assertions.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; allocator behavior is sensitive to allocation elision, platform allocator details, symbol linkage, and panic/abort handling.

## Test/Build Signals
Compiletest directives: no-prefer-dynamic. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present.

# Research: sources/rust/tests/ui/allocator/auxiliary/custom-as-global.rs

## Purpose
This UI test fixture exercises allocator integration, `#[global_allocator]`, allocation error handling, and allocator ABI diagnostics in `custom-as-global.rs`. It preserves a focused regression or parser/type-checker behavior under compiletest.

## Important APIs/Data Structures
Declared items include `get`, `ALLOCATOR`. Allocator-facing APIs include `GlobalAlloc`, `Allocator`, `Layout`, `System`, `Global`, `#[global_allocator]`, and allocation/deallocation hooks where they appear.

## Control Flow
The fixture defines helper functions (`get`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `#![crate_type = "rlib"]`
- `extern crate custom`
- `use std::sync::atomic::{AtomicUsize, Ordering}`
- `use custom::A`
- `#[global_allocator]`

## Integration Points
As an auxiliary crate, it is built to support sibling UI tests rather than to provide standalone assertions.

## Risks
allocator behavior is sensitive to allocation elision, platform allocator details, symbol linkage, and panic/abort handling.

## Test/Build Signals
Compiletest directives: no-prefer-dynamic. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present.

# Research: sources/rust/tests/ui/allocator/auxiliary/helper.rs

## Purpose
This UI test fixture exercises allocator integration, `#[global_allocator]`, allocation error handling, and allocator ABI diagnostics in `helper.rs`. It preserves a focused regression or parser/type-checker behavior under compiletest.

## Important APIs/Data Structures
Declared items include `work_with`.

## Control Flow
The fixture defines helper functions (`work_with`) that are reached through direct calls, auxiliary-crate use, or compile-time checking.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `#![crate_type = "rlib"]`
- `#![no_std]`
- `extern crate alloc`
- `use alloc::fmt`

## Integration Points
As an auxiliary crate, it is built to support sibling UI tests rather than to provide standalone assertions.

## Risks
allocator behavior is sensitive to allocation elision, platform allocator details, symbol linkage, and panic/abort handling.

## Test/Build Signals
Compiletest directives: no-prefer-dynamic. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present.

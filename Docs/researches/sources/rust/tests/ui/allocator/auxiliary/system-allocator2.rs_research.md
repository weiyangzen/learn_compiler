# Research: sources/rust/tests/ui/allocator/auxiliary/system-allocator2.rs

## Purpose
This UI test fixture exercises allocator integration, `#[global_allocator]`, allocation error handling, and allocator ABI diagnostics in `system-allocator2.rs`. It preserves a focused regression or parser/type-checker behavior under compiletest.

## Important APIs/Data Structures
Declared items include `A`. Allocator-facing APIs include `GlobalAlloc`, `Allocator`, `Layout`, `System`, `Global`, `#[global_allocator]`, and allocation/deallocation hooks where they appear.

## Control Flow
There is no substantive runtime path; compiletest parses the file and checks directives plus inline diagnostic expectations.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `#![crate_type = "rlib"]`
- `use std::alloc::System`
- `#[global_allocator]`

## Integration Points
As an auxiliary crate, it is built to support sibling UI tests rather than to provide standalone assertions.

## Risks
allocator behavior is sensitive to allocation elision, platform allocator details, symbol linkage, and panic/abort handling.

## Test/Build Signals
Compiletest directives: no-prefer-dynamic. No inline diagnostic markers were detected; success is determined by directive mode and runtime assertions if present.

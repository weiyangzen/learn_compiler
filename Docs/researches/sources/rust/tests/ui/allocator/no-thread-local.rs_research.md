# Research: sources/rust/tests/ui/allocator/no-thread-local.rs

## Purpose
This UI test fixture exercises allocator integration, `#[global_allocator]`, allocation error handling, and allocator ABI diagnostics in `no-thread-local.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `main`, `A`. Allocator-facing APIs include `GlobalAlloc`, `Allocator`, `Layout`, `System`, `Global`, `#[global_allocator]`, and allocation/deallocation hooks where they appear.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `#![feature(thread_local)]`
- `use std::alloc::System`
- `#[global_allocator]`

## Integration Points
It integrates with the Rust UI `allocator` suite through compiletest directives and `//~` annotations.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression; allocator behavior is sensitive to allocation elision, platform allocator details, symbol linkage, and panic/abort handling.

## Test/Build Signals
Compiletest directives: none detected; compiletest uses default behavior plus inline annotations if any. Inline diagnostic markers: ERROR=1. The expected build signal is matching compiler diagnostics.

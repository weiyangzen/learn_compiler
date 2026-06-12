# Research: sources/rust/tests/ui/allocator/allocator-args.rs

## Purpose
This UI test fixture exercises allocator integration, `#[global_allocator]`, allocation error handling, and allocator ABI diagnostics in `allocator-args.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `alloc`, `dealloc`, `main`, `A`, `S`. Important impl targets include `GlobalAlloc for A`. Allocator-facing APIs include `GlobalAlloc`, `Allocator`, `Layout`, `System`, `Global`, `#[global_allocator]`, and allocation/deallocation hooks where they appear.

## Control Flow
Execution or checking enters `main`, where unsafe blocks exercise low-level operations that the test is meant to constrain.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `use std::alloc::{GlobalAlloc, Layout}`

## Integration Points
It integrates with the Rust UI `allocator` suite through compiletest directives and `//~` annotations.

## Risks
unsafe or assembly-sensitive behavior may vary by target, backend, optimization level, or register validation changes; diagnostic text or span drift can break expected stderr without a semantic compiler regression; allocator behavior is sensitive to allocation elision, platform allocator details, symbol linkage, and panic/abort handling.

## Test/Build Signals
Compiletest directives: none detected; compiletest uses default behavior plus inline annotations if any. Inline diagnostic markers: ERROR=1. The expected build signal is matching compiler diagnostics.

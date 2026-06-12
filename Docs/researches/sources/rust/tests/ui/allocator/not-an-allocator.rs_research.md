# Research: sources/rust/tests/ui/allocator/not-an-allocator.rs

## Purpose
This UI test fixture exercises allocator integration, `#[global_allocator]`, allocation error handling, and allocator ABI diagnostics in `not-an-allocator.rs`. It is a negative diagnostic fixture with expected compiler errors annotated inline.

## Important APIs/Data Structures
Declared items include `main`, `A`. Allocator-facing APIs include `GlobalAlloc`, `Allocator`, `Layout`, `System`, `Global`, `#[global_allocator]`, and allocation/deallocation hooks where they appear.

## Control Flow
Execution or checking enters `main`, where expressions in `main` trigger parsing, type checking, borrow checking, linting, or diagnostics.

## Dependencies
Key dependencies and compiletest settings observed in this file:
- `revisions: u w`
- `[u] only-unix`
- `[w] only-windows`
- `#[global_allocator]`

## Integration Points
Revision directives make one source participate in multiple expected-output scenarios.

## Risks
diagnostic text or span drift can break expected stderr without a semantic compiler regression; allocator behavior is sensitive to allocation elision, platform allocator details, symbol linkage, and panic/abort handling.

## Test/Build Signals
Compiletest directives: revisions: u w; [u] only-unix; [w] only-windows. Inline diagnostic markers: ERROR=4. The expected build signal is matching compiler diagnostics.

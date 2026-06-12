# Research: sources/rust/tests/ui/union/union-basic.rs

## Purpose

`sources/rust/tests/ui/union/union-basic.rs` is a rustc UI test focused on union type layout, field access, derive behavior, and unsafe semantics. It provides positive run-pass coverage for the source pattern named by `union-basic.rs`.

## Important APIs/Data Structures

Important declared items are `union U`, `fn local`, `fn xcrate`, `fn main`. Imports and external crate hooks are `extern crate union`, `std::mem::{size_of, align_of, zeroed}`. The source also exercises `union declarations`, `unsafe operations`, `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `union U`, `fn local`, `fn xcrate`, `fn main`. Runtime validation uses 16 assertion expression(s). 4 explicit unsafe block(s) mark operations whose checking is part of the scenario. The expected end state is successful compilation and execution.

## Dependencies

Compiletest auxiliary build directives: `aux-build:union.rs`. Source-level dependencies include `extern crate union`, `std::mem::{size_of, align_of, zeroed}`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/union/union-basic.rs`. Compiletest reads the directives (`run-pass`, `aux-build:union.rs`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for union type layout, field access, derive behavior, and unsafe semantics.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `run-pass`, `aux-build:union.rs`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/union/union-basic.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.

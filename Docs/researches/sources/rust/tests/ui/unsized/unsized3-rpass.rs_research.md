# Research: sources/rust/tests/ui/unsized/unsized3-rpass.rs

## Purpose

`sources/rust/tests/ui/unsized/unsized3-rpass.rs` is a rustc UI test focused on DST, Sized bounds, unsizing, and unsized type diagnostics. It provides positive run-pass coverage for the source pattern named by `unsized3-rpass.rs`. The file-level comments state the scenario as: Test structs with always-unsized fields.

## Important APIs/Data Structures

Important declared items are `struct Foo`, `struct Bar`, `struct Baz`, `trait Tr`, `fn foo`, `struct St`, `impl Tr for St`, `fn foo`, `struct Qux`, `fn main`, plus 3 more. Imports and external crate hooks are `std::mem`, `std::ptr`, `std::slice`. The source also exercises `trait objects`, `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct Foo`, `struct Bar`, `struct Baz`, `trait Tr`, `fn foo`, `struct St`, plus 7 more. Runtime validation uses 10 assertion expression(s). 1 explicit unsafe block(s) mark operations whose checking is part of the scenario. The expected end state is successful compilation and execution.

## Dependencies

Source-level dependencies include `std::mem`, `std::ptr`, `std::slice`. Nightly feature gates appear in crate attributes: `unsize, ptr_metadata`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsized/unsized3-rpass.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for DST, Sized bounds, unsizing, and unsized type diagnostics.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsized/unsized3-rpass.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.

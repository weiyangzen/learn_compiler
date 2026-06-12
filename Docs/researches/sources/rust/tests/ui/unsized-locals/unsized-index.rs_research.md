# Research: sources/rust/tests/ui/unsized-locals/unsized-index.rs

## Purpose

`sources/rust/tests/ui/unsized-locals/unsized-index.rs` is a rustc UI test focused on unsized locals, unsized parameters, and dynamically sized rvalue handling. It provides positive run-pass coverage for the source pattern named by `unsized-index.rs`.

## Important APIs/Data Structures

Important declared items are `struct A`, `impl ops::Index<str> for A`, `type Output`, `fn index`, `impl ops::IndexMut<str> for A`, `fn index_mut`, `fn main`. Imports and external crate hooks are `std::ops`, `std::ops::Index`. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct A`, `impl ops::Index<str> for A`, `type Output`, `fn index`, `impl ops::IndexMut<str> for A`, `fn index_mut`, plus 1 more. Runtime validation uses 1 assertion expression(s). The expected end state is successful compilation and execution.

## Dependencies

Source-level dependencies include `std::ops`, `std::ops::Index`. Nightly feature gates appear in crate attributes: `unsized_fn_params`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsized-locals/unsized-index.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsized locals, unsized parameters, and dynamically sized rvalue handling.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsized-locals/unsized-index.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.

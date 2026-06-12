# Research: sources/rust/tests/ui/unsafe-binders/binder-sized-crit.rs

## Purpose

`sources/rust/tests/ui/unsafe-binders/binder-sized-crit.rs` is a rustc UI test focused on unsafe binder type checking, layout, and diagnostics. It provides positive compile-pass coverage for the source pattern named by `binder-sized-crit.rs`.

## Important APIs/Data Structures

Important declared items are `struct A`, `fn main`. Imports and external crate hooks are `std::unsafe_binder::wrap_binder`. The source also exercises `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct A`, `fn main`. 1 explicit unsafe block(s) mark operations whose checking is part of the scenario. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Source-level dependencies include `std::unsafe_binder::wrap_binder`. Nightly feature gates appear in crate attributes: `unsafe_binders`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe-binders/binder-sized-crit.rs`. Compiletest reads the directives (`check-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe binder type checking, layout, and diagnostics.

## Risks

Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `check-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe-binders/binder-sized-crit.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.

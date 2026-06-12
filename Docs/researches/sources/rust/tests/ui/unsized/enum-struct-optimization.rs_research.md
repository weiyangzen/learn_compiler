# Research: sources/rust/tests/ui/unsized/enum-struct-optimization.rs

## Purpose

`sources/rust/tests/ui/unsized/enum-struct-optimization.rs` is a rustc UI test focused on DST, Sized bounds, unsizing, and unsized type diagnostics. It provides positive run-pass coverage for the source pattern named by `enum-struct-optimization.rs`. The file-level comments state the scenario as: ! regression test for <https://github.com/rust-lang/rust/issues/18353> Test that wrapping an unsized struct in an enum which gets optimised does not ICE.

## Important APIs/Data Structures

Important declared items are `struct Str`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct Str`, `fn main`. The expected end state is successful compilation and execution.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsized/enum-struct-optimization.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for DST, Sized bounds, unsizing, and unsized type diagnostics.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsized/enum-struct-optimization.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.

# Research: sources/rust/tests/ui/unsized-locals/box-fnonce.rs

## Purpose

`sources/rust/tests/ui/unsized-locals/box-fnonce.rs` is a rustc UI test focused on unsized locals, unsized parameters, and dynamically sized rvalue handling. It provides positive run-pass coverage for the source pattern named by `box-fnonce.rs`.

## Important APIs/Data Structures

Important declared items are `fn call_it`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `trait objects`, ``FnOnce``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn call_it`, `fn main`. Runtime validation uses 1 assertion expression(s). The expected end state is successful compilation and execution.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsized-locals/box-fnonce.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsized locals, unsized parameters, and dynamically sized rvalue handling.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsized-locals/box-fnonce.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.

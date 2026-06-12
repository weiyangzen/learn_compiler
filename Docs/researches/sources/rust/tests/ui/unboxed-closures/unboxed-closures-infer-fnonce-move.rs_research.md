# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closures-infer-fnonce-move.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closures-infer-fnonce-move.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides positive run-pass coverage for the source pattern named by `unboxed-closures-infer-fnonce-move.rs`. The file-level comments state the scenario as: Test that we are able to infer a suitable kind for this `move` closure that is just called (`FnOnce`).

## Important APIs/Data Structures

Important declared items are `struct DropMe`, `fn drop`, `fn main`. Imports and external crate hooks are `std::mem`. The source also exercises ``FnOnce``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct DropMe`, `fn drop`, `fn main`. Runtime validation uses 1 assertion expression(s). The expected end state is successful compilation and execution.

## Dependencies

Source-level dependencies include `std::mem`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closures-infer-fnonce-move.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closures-infer-fnonce-move.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.

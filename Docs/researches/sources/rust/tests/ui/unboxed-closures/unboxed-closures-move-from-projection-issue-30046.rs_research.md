# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closures-move-from-projection-issue-30046.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closures-move-from-projection-issue-30046.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides positive run-pass coverage for a named regression for the source pattern named by `unboxed-closures-move-from-projection-issue-30046.rs`. The file-level comments state the scenario as: Test that this closure is inferred to `FnOnce` because it moves from `y.as<Option::Some>.0`:

## Important APIs/Data Structures

Important declared items are `fn foo`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises ``FnOnce``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn foo`, `fn main`. The expected end state is successful compilation and execution.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closures-move-from-projection-issue-30046.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closures-move-from-projection-issue-30046.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.

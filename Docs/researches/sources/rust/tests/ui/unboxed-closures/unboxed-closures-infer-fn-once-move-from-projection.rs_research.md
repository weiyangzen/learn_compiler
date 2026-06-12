# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closures-infer-fn-once-move-from-projection.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closures-infer-fn-once-move-from-projection.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides negative diagnostic coverage for the source pattern named by `unboxed-closures-infer-fn-once-move-from-projection.rs`. The file-level comments state the scenario as: Test that this closure is inferred to `FnOnce` because it moves from `y.0`. This affects the error output (the error is that the closure implements `FnOnce`, not that it moves from inside a `Fn` closure.)

## Important APIs/Data Structures

Important declared items are `fn foo`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises ``FnOnce``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn foo`, `fn main`. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Edition directives: `edition:2015..2021`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closures-infer-fn-once-move-from-projection.rs`. Compiletest reads the directives (`edition:2015..2021`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: `edition:2015..2021`. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closures-infer-fn-once-move-from-projection.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.

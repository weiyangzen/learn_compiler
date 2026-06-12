# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closures-counter-not-moved.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closures-counter-not-moved.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides positive run-pass coverage for the source pattern named by `unboxed-closures-counter-not-moved.rs`. The file-level comments state the scenario as: Test that we mutate a counter on the stack only when we expect to.

## Important APIs/Data Structures

Important declared items are `fn call`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises ``FnOnce``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn call`, `fn main`. Runtime validation uses 2 assertion expression(s). Inline `//~` annotations expect 3 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closures-counter-not-moved.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: warn=3. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closures-counter-not-moved.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.

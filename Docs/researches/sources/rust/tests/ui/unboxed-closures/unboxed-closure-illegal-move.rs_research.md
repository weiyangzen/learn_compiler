# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closure-illegal-move.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closure-illegal-move.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides negative diagnostic coverage for the source pattern named by `unboxed-closure-illegal-move.rs`. The file-level comments state the scenario as: Tests that we can't move out of an unboxed closure environment if the upvar is captured by ref or the closure takes self by reference.

## Important APIs/Data Structures

Important declared items are `fn to_fn`, `fn to_fn_mut`, `fn to_fn_once`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises ``FnOnce``, ``FnMut``, ``Fn``.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn to_fn`, `fn to_fn_mut`, `fn to_fn_once`, `fn main`. Inline `//~` annotations expect 4 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Nightly feature gates appear in crate attributes: `unboxed_closures, tuple_trait`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closure-illegal-move.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=4. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closure-illegal-move.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.

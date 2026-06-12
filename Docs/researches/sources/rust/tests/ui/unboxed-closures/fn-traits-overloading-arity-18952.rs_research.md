# Research: sources/rust/tests/ui/unboxed-closures/fn-traits-overloading-arity-18952.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/fn-traits-overloading-arity-18952.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides positive run-pass coverage for a named regression for the source pattern named by `fn-traits-overloading-arity-18952.rs`. The file-level comments state the scenario as: This issue tests fn_traits overloading on arity.

## Important APIs/Data Structures

Important declared items are `struct Foo`, `impl Fn<(isize, isize)> for Foo`, `fn call`, `impl FnMut<(isize, isize)> for Foo`, `fn call_mut`, `impl FnOnce<(isize, isize)> for Foo`, `type Output`, `fn call_once`, `impl Fn<(isize, isize, isize)> for Foo`, `fn call`, plus 6 more. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises ``FnOnce``, ``FnMut``, ``Fn``, `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct Foo`, `impl Fn<(isize, isize)> for Foo`, `fn call`, `impl FnMut<(isize, isize)> for Foo`, `fn call_mut`, `impl FnOnce<(isize, isize)> for Foo`, plus 10 more. Runtime validation uses 2 assertion expression(s). The expected end state is successful compilation and execution.

## Dependencies

Nightly feature gates appear in crate attributes: `fn_traits`, `unboxed_closures`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/fn-traits-overloading-arity-18952.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/fn-traits-overloading-arity-18952.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.

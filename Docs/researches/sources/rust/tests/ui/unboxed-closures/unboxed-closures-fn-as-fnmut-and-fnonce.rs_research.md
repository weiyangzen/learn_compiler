# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closures-fn-as-fnmut-and-fnonce.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closures-fn-as-fnmut-and-fnonce.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides positive run-pass coverage for the source pattern named by `unboxed-closures-fn-as-fnmut-and-fnonce.rs`. The file-level comments state the scenario as: Checks that the Fn trait hierarchy rules permit any Fn trait to be used where Fn is implemented.

## Important APIs/Data Structures

Important declared items are `struct S`, `impl Fn<(i32,)> for S`, `fn call`, `impl FnMut<(i32,)> for S`, `fn call_mut`, `impl FnOnce<(i32,)> for S`, `type Output`, `fn call_once`, `fn call_it`, `fn call_it_mut`, plus 2 more. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises ``FnOnce``, ``FnMut``, ``Fn``, `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct S`, `impl Fn<(i32,)> for S`, `fn call`, `impl FnMut<(i32,)> for S`, `fn call_mut`, `impl FnOnce<(i32,)> for S`, plus 6 more. Runtime validation uses 2 assertion expression(s). The expected end state is successful compilation and execution.

## Dependencies

Nightly feature gates appear in crate attributes: `unboxed_closures, fn_traits`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closures-fn-as-fnmut-and-fnonce.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closures-fn-as-fnmut-and-fnonce.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.

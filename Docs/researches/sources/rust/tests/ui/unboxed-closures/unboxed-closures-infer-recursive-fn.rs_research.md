# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closures-infer-recursive-fn.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closures-infer-recursive-fn.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides positive run-pass coverage for the source pattern named by `unboxed-closures-infer-recursive-fn.rs`. The file-level comments state the scenario as: Test that we are able to infer a suitable kind for a "recursive" closure. As far as I can tell, coding up a recursive closure requires the good ol' [Y Combinator]. [Y Combinator]: https://en.wikipedia.org/wiki/Fixed-point_combinator#Y_combinator

## Important APIs/Data Structures

Important declared items are `struct YCombinator`, `fn new`, `fn call`, `fn call_mut`, `type Output`, `fn call_once`, `fn main`. Imports and external crate hooks are `std::marker::PhantomData`. The source also exercises `trait objects`, ``FnOnce``, ``FnMut``, ``Fn``, `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct YCombinator`, `fn new`, `fn call`, `fn call_mut`, `type Output`, `fn call_once`, plus 1 more. Runtime validation uses 1 assertion expression(s). The expected end state is successful compilation and execution.

## Dependencies

Source-level dependencies include `std::marker::PhantomData`. Nightly feature gates appear in crate attributes: `fn_traits, unboxed_closures`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closures-infer-recursive-fn.rs`. Compiletest reads the directives (`run-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Because this is positive coverage, optimizations or borrow/type-checking changes that accidentally accept a different path may not be visible unless the assertions still cover the intended value flow.

## Test/Build Signals

Compiletest directives: `run-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closures-infer-recursive-fn.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.

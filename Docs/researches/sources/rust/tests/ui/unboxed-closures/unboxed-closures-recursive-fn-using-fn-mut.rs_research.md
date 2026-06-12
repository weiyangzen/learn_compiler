# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closures-recursive-fn-using-fn-mut.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closures-recursive-fn-using-fn-mut.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides negative diagnostic coverage for the source pattern named by `unboxed-closures-recursive-fn-using-fn-mut.rs`. The file-level comments state the scenario as: An erroneous variant of `run-pass/unboxed_closures-infer-recursive-fn.rs` where we attempt to perform mutation in the recursive function. This fails to compile because it winds up requiring `FnMut` which enforces linearity.

## Important APIs/Data Structures

Important declared items are `struct YCombinator`, `fn new`, `fn call_mut`, `type Output`, `fn call_once`, `fn main`. Imports and external crate hooks are `std::marker::PhantomData`. The source also exercises `trait objects`, ``FnOnce``, ``FnMut``, `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct YCombinator`, `fn new`, `fn call_mut`, `type Output`, `fn call_once`, `fn main`. Runtime validation uses 1 assertion expression(s). Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Source-level dependencies include `std::marker::PhantomData`. Nightly feature gates appear in crate attributes: `fn_traits, unboxed_closures`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closures-recursive-fn-using-fn-mut.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closures-recursive-fn-using-fn-mut.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.

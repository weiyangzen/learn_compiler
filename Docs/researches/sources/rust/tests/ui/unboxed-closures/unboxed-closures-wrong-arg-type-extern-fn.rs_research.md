# Research: sources/rust/tests/ui/unboxed-closures/unboxed-closures-wrong-arg-type-extern-fn.rs

## Purpose

`sources/rust/tests/ui/unboxed-closures/unboxed-closures-wrong-arg-type-extern-fn.rs` is a rustc UI test focused on closure trait lowering, call sugar, and closure kind inference. It provides negative diagnostic coverage for the source pattern named by `unboxed-closures-wrong-arg-type-extern-fn.rs`. The file-level comments state the scenario as: Tests that unsafe extern fn pointers do not implement any Fn traits.

## Important APIs/Data Structures

Important declared items are `fn square`, `fn call_it`, `fn call_it_mut`, `fn call_it_once`, `fn a`, `fn b`, `fn c`, `fn main`. Imports and external crate hooks are `std::ops::{Fn, FnMut, FnOnce}`. The source also exercises ``FnOnce``, ``FnMut``, `unsafe operations`, `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn square`, `fn call_it`, `fn call_it_mut`, `fn call_it_once`, `fn a`, `fn b`, plus 2 more. Inline `//~` annotations expect 3 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Source-level dependencies include `std::ops::{Fn, FnMut, FnOnce}`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unboxed-closures/unboxed-closures-wrong-arg-type-extern-fn.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for closure trait lowering, call sugar, and closure kind inference.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=3. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unboxed-closures/unboxed-closures-wrong-arg-type-extern-fn.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.

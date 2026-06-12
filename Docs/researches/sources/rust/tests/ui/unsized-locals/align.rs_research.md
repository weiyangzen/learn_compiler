# Research: sources/rust/tests/ui/unsized-locals/align.rs

## Purpose

`sources/rust/tests/ui/unsized-locals/align.rs` is a rustc UI test focused on unsized locals, unsized parameters, and dynamically sized rvalue handling. It provides negative diagnostic coverage for the source pattern named by `align.rs`. The file-level comments state the scenario as: Test that unsized locals uphold alignment requirements. Regression test for #71416.

## Important APIs/Data Structures

Important declared items are `struct A`, `impl A`, `fn f`, `fn mk`, `fn main`. Imports and external crate hooks are `std::any::Any`. The source also exercises `trait objects`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct A`, `impl A`, `fn f`, `fn mk`, `fn main`. Runtime validation uses 2 assertion expression(s). Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Source-level dependencies include `std::any::Any`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsized-locals/align.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsized locals, unsized parameters, and dynamically sized rvalue handling.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsized-locals/align.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.

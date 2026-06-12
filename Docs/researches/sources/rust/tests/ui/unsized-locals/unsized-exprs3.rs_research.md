# Research: sources/rust/tests/ui/unsized-locals/unsized-exprs3.rs

## Purpose

`sources/rust/tests/ui/unsized-locals/unsized-exprs3.rs` is a rustc UI test focused on unsized locals, unsized parameters, and dynamically sized rvalue handling. It provides negative diagnostic coverage for the source pattern named by `unsized-exprs3.rs`.

## Important APIs/Data Structures

Important declared items are `fn main`. Imports and external crate hooks are `extern crate ufuncs`, `ufuncs::udrop`. The source also exercises `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn main`. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Compiletest auxiliary build directives: `aux-build:ufuncs.rs`. Source-level dependencies include `extern crate ufuncs`, `ufuncs::udrop`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsized-locals/unsized-exprs3.rs`. Compiletest reads the directives (`aux-build:ufuncs.rs`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsized locals, unsized parameters, and dynamically sized rvalue handling.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `aux-build:ufuncs.rs`. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsized-locals/unsized-exprs3.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.

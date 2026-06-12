# Research: sources/rust/tests/ui/unsafe/unsafe_op_in_unsafe_fn/wrapping-unsafe-block-sugg.rs

## Purpose

`sources/rust/tests/ui/unsafe/unsafe_op_in_unsafe_fn/wrapping-unsafe-block-sugg.rs` is a rustc UI test focused on unsafe operation checking, unsafe block diagnostics, and lints. It provides negative diagnostic coverage for the source pattern named by `wrapping-unsafe-block-sugg.rs`. The file-level comments state the scenario as: FIXME: https://github.com/rust-lang/rust/issues/112504 FIXME: ~^ NOTE an unsafe function restricts its caller, but its body is safe by default

## Important APIs/Data Structures

Important declared items are `fn unsf`, `fn foo`, `fn bar`, `static mut`, `fn baz`, `macro_rules! unsafe_macro`, `fn unsafe_in_macro`, `fn unsafe_in_external_macro`, `fn main`. Imports and external crate hooks are `extern crate external_unsafe_macro`. The source also exercises `unsafe operations`, `extern items or ABI declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn unsf`, `fn foo`, `fn bar`, `static mut`, `fn baz`, `macro_rules! unsafe_macro`, plus 3 more. Inline `//~` annotations expect 43 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Compiletest auxiliary build directives: `aux-build:external_unsafe_macro.rs`. Source-level dependencies include `extern crate external_unsafe_macro`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe/unsafe_op_in_unsafe_fn/wrapping-unsafe-block-sugg.rs`. Compiletest reads the directives (`run-rustfix`, `aux-build:external_unsafe_macro.rs`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe operation checking, unsafe block diagnostics, and lints.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic. Macro expansion can hide the original source span, so fixes must preserve diagnostics at the user-facing invocation site. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `run-rustfix`, `aux-build:external_unsafe_macro.rs`. Inline diagnostic markers: error=8, note=35. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe/unsafe_op_in_unsafe_fn/wrapping-unsafe-block-sugg.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
